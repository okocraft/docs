# Writing Scenarios

A scenario turns one planned operation into code that creates the condition, performs the action, and records evidence. It lives in the repository's `e2e/` folder. The package provides `scenario`, `E2eEnv` (server + bots + helper wrappers) and the context `t` that records checks, and `proxyScenario` with `ProxyEnv` for a Velocity plugin. `paper-e2e init` writes a smoke scenario to start from; the README of `paper-e2e` lists what `env` offers. `paper-e2e check` enforces the structure below mechanically; run it (with `--fix`) before `run`.

## 1. Mapping from TESTING.md

The planned operations are usually `OP-xxx`, but a repository's `TESTING.md` may use another prefix (for example `BT-xxx` for baseline smoke tests). Use its IDs unchanged as the scenario `id` (the file is `<id lower-case>.scenario.ts`); the `covers` of the checks default to the `Covers:` of the plan item. Write down in the report that they correspond to `OP-xxx` here.

| TESTING.md | Scenario |
| --- | --- |
| `OP-xxx` Setup | `setupCommands`, `files` and the bots in `bots`, plus the arrangement at the start of `run` (or `setup`) |
| `OP-xxx` Operation | One `t.step(...)` per action in `run` (bot chat/commands, console commands, teleports), titled with the action |
| `OP-xxx` Verify / PASS criteria | `t.check({ key, title, observed, expect })`: each criterion is one named entry of `expect`, worded as the player sees it |
| `Covers` (`VP`, `CB`, `DP`) | Nothing to write: it is the default `covers` of the checks. Narrow a check with `covers: [...]` only when it proves part of it (the IDs must be in the plan) |

One scenario per operation keeps the traceability simple. Merge several observations into one scenario when the operation does, as planned.

## 2. Shape of a scenario

```ts
import { scenario } from "@okocraft/paper-e2e";

/** The per-player hug cooldown (CB-004), plus a margin. */
const HUG_COOLDOWN_MS = 1_200;

export default scenario({
  id: "BT-003",
  title: "/hug hugs another player, and /hug on oneself gives the self-hug message",
  bots: ["Alice", "Bob"],
  setupCommands: ["difficulty peaceful"],
  async run(env, t) {
    const [alice, bob] = [env.bot("Alice"), env.bot("Bob")];
    await env.gather("Alice", "Bob");                       // arrange

    await t.step("Alice runs /hug Bob", async () => {       // act
      await env.act(() => alice.chat("/hug Bob"), { until: () => bob.messages.length > 0 });
      const [a, b] = [alice.received(), bob.received()];    // observe
      t.check({                                             // assert
        key: "player",
        title: "Alice and Bob get the player-to-player feedback",
        observed: { alice: a, bob: b },
        expect: {
          "Alice is told she hugged Bob": a.messages.some((m) => m.includes("Hugged Bob!")),
          "Bob is told Alice hugged him": b.messages.some((m) => m.includes("Alice hugged you!")),
        },
      });
    });

    await t.pause(HUG_COOLDOWN_MS, "let Alice's hug cooldown expire");
    // the next step...
  },
});
```

- **Arrange, act, observe, assert, in that order, per step.** Do not interleave: finish observing before the `t.check`, and do not act inside `expect`.
- `t.check` takes the check's `key` (the report id is `<scenario id>:<key>`), a `title` that says what a player or operator observes, `observed` (the raw values: they become the evidence; do not stringify them), and `expect` (every entry is a named condition; a failing check lists the names that were not met). Use `t.unverified({ key, title, reason })` for anything the scenario cannot establish.
- Every scenario gets the check `<id>:server-errors` for free. Do not write one. Errors the scenario provokes on purpose go in `expectedErrors: [{ pattern, because }]`, and the `because` names the plan item or documented failure mode that makes them expected.

## 3. Rules for good scenarios

- **Assert on observations.** Use `bot.messages` (text and translation key), `bot.packets`, helper output (`env.position`, `env.helper`), and server log lines. Do not assert that a command "ran".
- **Wait for the answer, not for time.** `env.act` (with `until`) and `env.settle` collect what the game sends; `env.waitUntil`, `bot.waitFor` and `server.runUntil` wait for what must happen. There is no `sleep`: `t.pause(ms, reason)` is for game time (a cooldown) and for the window of a negative check, sized from the plugin's timing, and the reason says why that long. Name the number as a constant with its source (`HUG_COOLDOWN_MS`).
- **Write a negative check with `t.checkAbsent`**, never with `t.check`: it requires the control and the window, and the result is `UNVERIFIED` when the control did not pass.
- **Pair every negative with a control.** For "player A must not receive X", also assert that player B does, in the same run. For "action denied", also assert it succeeds for an allowed actor or outside the protected area.
- **When the control itself depends on the plugin, build another one.** If the plugin is what makes the positive case happen (for example the effect you want to compare against is the plugin's own), a plain "without the plugin" control is not available. Then use a control that does not need the plugin's logic: a second target that the plugin must treat differently (excluded vs. included), a run with the plugin's feature switched off by configuration, or the same scenario with the vanilla process only (for example random ticks) and the observation window fixed in advance. Say in the report which control you used and why.
- **Count, do not just detect.** Count deliveries to catch duplicates.
- **Await every harness call that returns a promise** (the lint names them): `step`, `act`, `settle`, `waitUntil`, `say`, `sayUntil`, `teleport`, `gather`, `give`, `hold`, `forceload`, `setWorldBorder`, `worldBorderSize`, `listen`, `matches`, `waitForPlayerAt`, `waitForBlock`, `lookAt`, `lookUp`, `dig`, `setBlock`, `fill`, `count`, `permission` and so on. `events`, `rightClickBlock`, `leftClickBlock`, `useHeldItem`, `swingArm`, `spectate`, `absorb` and `chat` do not.
- **Use fixed, deterministic setups.** Teleport players to known coordinates (`env.gather`, `env.teleport`), spawn entities with fixed names, set difficulty and gamerules. `env.act` clears the buffers of **all** bots right before the action, not only the acting one: read what another bot received before the next `act`. `env.say` and `env.sayUntil` clear only the bot that speaks.
- **`observe` returns copies.** `t.check` renders `observed` at once, so anything goes there. `t.checkAbsent` stores what `observe` returned and renders it when the scenario ends, so return plain values (counts, `[...bot.messages]`, `bot.received().messages`), not a live view such as `bot.messages` or the `received()` object, whose serialization reads the live buffers. The lint rejects any `try` statement (`try/catch` and `try/finally`) and `JSON.stringify` in scenarios and a scenario id inside a check key, and a `t.step` inside a `t.step` throws; `t.checkAbsent`'s `observe` runs after its window on purpose.
- **Reset between actions.** Put players and entities back (or spawn fresh ones) so one step does not change the next step's starting state. Players who die respawn automatically; re-teleport them.
- **Check the whole matrix when the plugin has rules.** For allow/deny/unset flags or modes, enumerate the cases (member, non-member, bypass, outside) instead of a single happy path.
- **Compare with the platform when the plugin reproduces platform behavior.** Run the same scenario without the plugin (`paper-e2e run --control`) and compare, instead of relying on remembered expectations. A check that proves the plugin must fail there.
- **Test persistence through a graceful restart.** Stop the server, check the file, start again with `fresh: false`, and observe behavior, not only the file.
- **Test permissions through the real path.** Grant or deny the node with `env.permission(...)` (LuckPerms), then run the command as a non-operator bot and assert on the server's answer and on the unchanged behavior. Check the default, granted, and denied states.
- **Record the exact observation.** Put the received text, packet name, coordinates, or counts in `observed`.
- **Word expectations as what is observed**, not as the implementation: `"Bob is told Alice hugged him"`, not `"b.messages[0] === ..."`. Each pass criterion of the plan item maps to at least one expectation, and a check with more than four expectations is usually two checks.
- **One plan item, one file.** A scenario file does not test a neighbor's operation. Helpers shared by several scenarios of the repository go in `support.ts` and are about the plugin's domain (what a hug looks like), never about the harness; a harness helper that several repositories need belongs in the package.
- **Undecided behaviour: write the expected behaviour and skip it.** When the plugin's behaviour looks wrong but the owner has not decided, write the scenario for the behaviour you consider correct and add `skip: "<the question for the owner>"` (a non-empty string literal). It is reported as `SKIPPED` with the reason, does not fail the run and keeps the plan item covered. Do not weaken the expectation to match the plugin and do not leave it failing. `--only <id>` or `--include-skipped` runs it for investigation; its results never count. Tell the owner about it; they remove the skip, change the expectation or delete the scenario.

## 4. Useful recipes

| Need | How |
| --- | --- |
| Permission-gated setup through real commands | `await env.permission(name, "<node>", "true")` (LuckPerms), then the bot sends the command (for WorldEdit/WorldGuard: `//pos1`, `//pos2`, `/rg define`, `/rg flag`). `op` only when the plan item tests operators themselves |
| Kill a player and observe the death message | console `minecraft:kill <name>` (`bot.died` tells that this bot died since its last `clear`); read `messages` whose `translate` starts with `death.` and the death screen packet (`death_combat_event`) |
| Entity interaction | `e2espawn`, then `bot.useEntity(id, { sneaking })` / `bot.raw.attack(...)`; read health with `e2ehealth`. Do not use `bot.raw.activateEntity`: it always sends `sneaking: false`, so a plugin that reacts to sneak + click looks like it does nothing, and the check passes for the wrong reason. Test both sneaking states. |
| Particles, sounds, chat packets | Declare `recordPackets` for the bot (`/world_particles|sound_effect/`), then read `bot.received()` (`particles("heart")`, `sounds(id)`) or `bot.particles` and `bot.sounds`. A sound is a registry id, and the client's registry data is not reliable for recent versions: learn the id from the server with `await env.learnSound(player, "minecraft:entity.cat.purr")` and compare `sound.id`. (`/playsound` sends the sound by name, so it cannot be used for this.) |
| Items | `await env.give(name, item, count)` waits until the item is in the inventory (`{ replace: true }` empties it first); `await env.hold(name, item, count)` empties the whole inventory (armor and off hand too) and leaves exactly that in the main hand; `bot.heldItem`, `bot.inventoryCount(item)` |
| A player clicks | `bot.rightClickBlock(x, y, z, { face })` (place the held block against that face, use the held item on the block), `bot.useHeldItem()` (right-click in the air), `bot.leftClickBlock(x, y, z)` (the break packet; instant in creative mode), `await bot.lookAt(x, y, z)`, `await bot.lookUp()`, `bot.swingArm()`. `lookAt`/`lookUp` send a rotation to the server, but the server reads it only from the next `use_item` (`useHeldItem`) or `look` packet: a block click, a swing and a break do not carry one. They return once the packet is sent: wait with `env.act`. Do not reach into `bot.raw._client` |
| Equipment changes | `e2eequip <player> <slot> <material>` |
| Teams | console `minecraft:team add/join/modify` |
| Another dimension | `env.teleport(name, x, y, z, { world })`, `env.inWorld(world, command)`; `await env.forceload(from, to, { world })` the chunks you use (`from`/`to` are `[x, z]` pairs; positions elsewhere are `{ x, y, z }` objects, and `setBlock`/`fill`/`count` take separate numbers or `[x, y, z]` arrays); `env.setWorldBorder({ size, center, world })` |
| Keep a bot alive or in place | `env.spectate(name)` (flies, no fall damage; still dies in the void), `env.absorb(name)` (1024 health of absorption, survives the void for a while), `bot.died` (did this bot die since its last `clear()`; another player's death does not count) |
| Read the world with a command | `await env.matches("minecraft:execute in <dimension> if entity @e[...x=..,y=..,z=..,distance=..]")` (count; 0 when it failed; the command is sent as written, so the prefix is yours; `env.inWorld(world, command)` likewise prefixes only the `execute`), `env.waitForPlayerAt(name, at, { world })`, `env.waitForBlock(at, block)`. Select by coordinates: `execute at <entity>` prints nothing on failure |
| Weather the client was told | `bot.rainLevel`, `bot.thunderLevel` (0 to 1) |
| Place or remove blocks | `env.setBlock(...)` / `env.fill(...)` to build, `env.count(material, from, to)` to read. These console commands, including `destroy` mode, do **not** fire `BlockBreakEvent` or other player events. To exercise a plugin's break handler, let a bot dig: `gamemode creative <name>`, teleport it next to the block, `await bot.dig(x, y, z)`. If that is not possible, mark the check `UNVERIFIED` instead of testing a different path. |
| Per-scenario configuration | `files: { "plugins/<Plugin>/config.yml": "..." }` in the scenario (written before the server starts); for another jar, put it into `plugins/` before `run` |
| Observe an event's final state | `await env.listen("fully.qualified.EventClass")`, then `env.events(env.server.mark(), "EventName")` (Paper only; `EventName` is the simple name of the concrete class that was called): `cancelled`, `player`, `entity`, `world` (the destination for a teleport) and `reason` (portal create reason, teleport cause), best effort from the getters the event has, after all listeners ran. On a proxy use `await env.helper("e2elisten <event class>")`; its lines carry `allowed=`, which `events` does not parse |
| Another plugin cancels an event | `e2ecancel <fully.qualified.EventClass>` (cancels at the lowest priority and logs `E2E CANCELLED`) |
| Wait for something that happens eventually | `await env.waitUntil(async () => (await env.count(...)) === 0, 20_000)`: it returns as soon as the condition holds |
| A login that is refused | `await env.tryJoin("Bob")` returns `{ joined: false, reason }` |
| A proxy plugin | `proxyScenario({ backends: ["hub", "game"], setupCommands, files, ... })`; `env.serverOf(name)`, `env.players()`, `env.execute(player, command)`, `env.waitForCommand(name)`, `env.backend(name).command("kick Alice reason")`. Velocity limits logins per address; the test proxy disables that |
| Vehicles | place a rideable entity, drive it with repeated velocity from a helper or command, and sample the passenger's position |

## 5. Common causes of wrong results

- The check passes without the plugin. The platform often does the same thing on its own: vanilla leaf decay fires the same event as a decay plugin, and Velocity sends a kicked player to its first server by itself. Run `paper-e2e run --control` for every new scenario (it fails when a scenario has no check that failed), and make the platform's own behavior unable to explain the result (turn `random_tick_speed` off; use a fallback server that is not the proxy's first server).
- The wrong jar was tested. The plugin jar of a Gradle build is the shadow jar of `./gradlew build`; a stale jar left in `build/libs` is installed without any error. Compare the SHA-256 in the report header.
- The control channel is broken (the bot died, was disconnected, or missed messages), so a "not received" result is meaningless. Always include the control.
- A previous step left state behind (dead players, leftover entities, active effects).
- Timing: the observation window is too short for scheduled work, or the check ran before the server applied a teleport.
- The scenario, not the plugin, is wrong. Before reporting a plugin defect, look at the server log and reproduce once more with extra logging.
