# Environment and Execution

The tooling is the package `@okocraft/paper-e2e` ([okocraft/public-ops `paper-e2e`](https://github.com/okocraft/public-ops/tree/main/paper-e2e); its README is the reference for commands and the config format). This file explains the decisions and the pitfalls.

## 1. Prerequisites

| Need | Notes |
| --- | --- |
| Java matching the Minecraft version | Paper for current Minecraft needs a recent JDK (check the Paper requirements for the version). The CLI uses `$JAVA_HOME` or `--java`. |
| Node.js 24+ | The CLI is plain JavaScript; scenarios are TypeScript run by Node's type stripping. Nothing is installed in the repository (no `package.json`, no lockfile). |
| The plugin built by its own Gradle build | `./gradlew build`; the E2E config lists the jars. |
| Network | Paper and Velocity (PaperMC Fill API), ViaVersion/ViaBackwards (Hangar), LuckPerms, npm. Behind an HTTP proxy set `NODE_USE_ENV_PROXY=1`. |

No Minecraft account and no human client are needed.

Check the versions before starting, because a mismatch fails late and unclearly: `node --version` (24+) and `java --version` (recent Paper needs Java 25, while the machine's default may be older). Getting them without root: download a Temurin JDK tarball from <https://adoptium.net/temurin/releases/> and a Node.js tarball from <https://nodejs.org/dist/latest-v24.x/>, extract both into a work directory, put their `bin` directories first in `PATH` and set `JAVA_HOME`. If the required runtime is not installed, install it before doing anything else instead of working around it.

## 2. Set up and run

```sh
./gradlew build                               # the plugin jars the config lists
# CLI = the command of the paper-e2e README (npx --package <release URL of the version in e2e.config.json> paper-e2e)
$CLI init                                     # once: creates e2e/ (a Velocity plugin: --platform velocity --backend-minecraft <version>)
$CLI run                                      # `$CLI typecheck` checks the scenarios
```

Run `init` from the repository root (it also works from inside `e2e/`: it finds the folder with `gradle/libs.versions.toml` and never creates `e2e/e2e/`). `init` reads the plugin name from the jar in `build/libs` and the Minecraft (or Velocity) version from `gradle/libs.versions.toml`; pass `--minecraft` / `--plugin-name` when it cannot. Edit `e2e/e2e.config.json` for what the plugin needs:

- `dependencies`: `"luckperms"`, or `{ "url", "sha256" }` for another plugin (a checksum is required).
- `reset`: plugin data that must not survive between scenarios (`plugins/<Plugin>`, `ops.json`, `usercache.json`, LuckPerms data). Worlds are always fresh. Plugin data and server files otherwise survive, so a result can depend on an earlier scenario.

`setupCommands` run on the Paper server (or the proxy) and are checked for rejection. Keep the plugin's own commands out of them: under `--control` the plugin is not installed, the command is unknown, and the scenario crashes (a crash does not count as a failing check). Use vanilla commands and the dependencies' commands (LuckPerms) there, and run the plugin's commands from the scenario.

Every scenario starts a new server (a new proxy and new backends for a proxy plugin). The first run downloads and caches Paper; later runs only replace the plugin jars. Check that the plugin loaded: the log has `Enabling <Plugin>` (Paper) or `Loaded plugin <id>` (Velocity) and no `ERROR` or exception caused by it. The smoke scenario of `init` checks this. Treat unrelated startup noise explicitly and say so in the report; `No key layers in MapLike[{}]` is printed as `ERROR` on every start of the flat test world and is harmless (`server.errors()` skips it).

If the Paper version you need is not available, use the nearest available version at or above the plugin's minimum, and record the difference.

## 3. Bots and protocol versions

Bots are real protocol clients (mineflayer). `chooseClientVersion` picks the newest client version the library supports.

- Server version supported by the library: connect natively.
- Server newer than the library: install ViaVersion + ViaBackwards on the server and connect with the newest supported client. **The report must say so**: packet shapes and client-visible behavior can differ from a native client.
- If neither works, run what you can and mark the rest `UNVERIFIED`.

Per-bot options are set where the bot is declared (`bots: [{ username, recordPackets, locale }]`, or `env.join`). `recordPackets` is a regular expression on packet names; the default keeps only death and merchant packets, so declare what the check needs (for example `/world_particles|sound_effect|system_chat/`). `locale` sets the client language (`ja_JP`) for plugins that translate messages per player.

Known harness behavior: the library's movement packets for recent versions can be rejected by the server ("Invalid move player packet"), so the harness drops the bot's own movement packets. It keeps the one answer to every server teleport (join, `tp`, respawn): until the server has it, it ignores the bot's block placements and other actions, which looks like a plugin cancelling them. Bots stand still. Move them with `tp`; walking-dependent behavior is not tested this way.

The bots connect with the newest protocol the library supports, through ViaVersion and ViaBackwards when the server is newer (the report says `translated`): rendering and some client-side behavior differ from a native client.

## 4. Controlling the game

Prefer, in this order:

1. The harness methods that wrap the common jobs, awaited: `env.give`, `env.hold`, `env.teleport`, `env.forceload`, `env.setWorldBorder`, `env.setBlock`/`env.fill`, `env.matches`, `env.waitForPlayerAt`, `env.listen`/`env.events`, `env.permission`, `bot.rightClickBlock`, `bot.useHeldItem`, `bot.rainLevel` (see the package README). They send the vanilla commands with the `minecraft:` prefix, because EssentialsX and others replace `tp`, `give`, `kill`, `weather`, `gamemode` (Essentials also moves a teleport away from water).
2. The plugin's real commands and permissions, run by a bot that holds the permission through LuckPerms. This also covers command registration and permissions.
3. Vanilla console commands, with the `minecraft:` prefix (`minecraft:tp`, `minecraft:execute in <dimension> run minecraft:tp ...`): `tp`, `kill`, `effect`, `setblock`, `summon`, `gamerule`, `team`, `difficulty`, `data get`, `execute`.
4. The helper plugin's commands: `e2epos` (read position), `e2espawn`/`e2ehealth`/`e2eexists` (entities), `e2eequip`, `e2esound` (play a sound the way plugins do), `e2ecount` (count blocks in a cuboid), `e2elisten` (log an event class after all other listeners), `e2ecancel` (cancel an event class, to test that a plugin respects another plugin). On a proxy: `e2eplayers`, `e2eservers`, `e2ecommand`, `e2eexec`, `e2elisten`. They print structured `E2E <TAG> key=value` lines that the harness parses.

Observe in this order of strength: what a bot received (messages, packets), then server state read through the helper or `data get`, then log lines. Prefer a bot's received data for anything a player should see.

### Permissions

For checks that depend on permissions, use a real permission plugin: `"dependencies": ["luckperms"]` in the config installs LuckPerms, and Paper scenarios call `env.permission(player, node, "true" | "false" | "unset")` (`lp user <player> permission ...`). On a Velocity proxy LuckPerms' command is `lpv`; it has no helper, so grant to a group before the players join (`setupCommands: ["lpv group default permission set <node> true"]`) or run `lpv` on the proxy console.

- Do not op the bot under test: operators get Bukkit's `default: op` permissions, which hides missing grants. The "allowed" control is a bot that was granted the node through LuckPerms. `op` is only for a plan item that tests operators themselves.
- Cover the default state (no grant), an explicit grant, and an explicit denial.
- The user must exist: let the bot join first, then set the node. LuckPerms looks users up by lowercase name; if the log says the user was not found, check the name before concluding anything about the plugin.
- `lp user <name> permission check <node>` shows what LuckPerms resolved. It proves the setup, not the plugin's behavior, so it never replaces the observation below.
- Confirm the effect from what the bot receives, and take a control from before the grant, as the permission plugin's own log line only shows that the node was stored.

## 5. Execution

```sh
paper-e2e run [--only <id>]... [--parallel <n>] [--control]
```

- Each scenario runs on a fresh server; the server is stopped gracefully so persistence checks work, and killed on harness exit.
- Output in `e2e/.e2e/report`: `report.md` (with the environment header), `results.json`, and the console log of every scenario and server in `logs/` (every console line and every command sent).
- Exit code is non-zero when a check fails.
- `--control` installs without the plugin under test: use it once per new scenario to show that its checks can fail (see the guideline).

### Keeping a run short

Measured on a real run (28 server starts for 9 scenarios, about 20 minutes of server time): about half of the time is boot, bot joining and shutdown, which every fresh server pays, and most of the rest is fixed sleeps. Plan for it:

- Use `--parallel <n>` (at most one worker per CPU core) to run independent scenarios at once. Each still gets a fresh server on its own port. Four sample scenarios took 86 s one after another and 35 s with four workers.
- The first `run` creates a start-up archive (`e2e/.e2e/server/.e2e/app.jsa`); each later start is about 5 s faster. Delete it after changing Java or `paper.jar` (`--refresh` re-downloads everything).
- After a fix, re-run only what is needed with `--only <id>`; run the whole set once at the end. Re-runs and exploratory probes were a large share of the measured server time.
- Explore on one long-lived server (start it once, send commands, read the log) instead of starting a server per question, then write the result down as a scenario.
- Wait for the condition: `sayUntil`, `helper`, `permission`, `waitFor` and `runUntil` return when the server has answered. A check that something does **not** happen needs a fixed window; keep it as short as the plugin's own timing allows (a cooldown sets the minimum) and give it a control.
- When a build step fails on a rate limit (Gradle 429), do not wait with fixed sleeps and retry blindly. Fall back to the offline/`mavenLocal` route at once and state the deviation.
- Run long steps in the background and check a condition (a file, a log line) instead of sleeping for a guessed time.

## 6. Pitfalls

- Gamerule and command names change between Minecraft versions (recent versions use snake_case such as `spawn_mobs`, `show_death_messages`). A setup command the server rejects now fails the scenario with the command and the answer; a rejected command inside a scenario (`server.run`) is not detected, so read its answer.
- `worldborder center` takes block-centred coordinates when given integers: `0 0` is `0.5 0.5`. Write `x.0 z.0` (`env.setWorldBorder` does).
- Void damage ignores game modes: a spectator bot below the world dies too. Give a bot that has to stay there `env.absorb(name)` (absorption 255, 1024 health).
- On a fresh End world the platform near the origin is overwritten by the dragon fight's exit portal: build at least 500 blocks away (`x = 500`).
- `execute at <entity> if ...` prints nothing when it fails, `execute in <dimension> if ...` prints `Test failed`: select by coordinates (`env.matches`).
- A dropped item is picked up again by the standing bot after about 2 s: a "nothing was dropped" check needs a server round trip after the use and a short window, well below 2 s.
- `/minecraft:list` is not a command here: to see that the console answers, run `minecraft:time query daytime`.
- A plugin with a web server or other port (Plan on 8804) clashes between parallel servers: disable it in the test config (`files`), and put its data folder in `reset`.
- Chunks that are not entity-ticking freeze moving entities (for example a minecart driven toward a boundary). Use `forceload add` for the path.
- Do not kill the server with `pkill -f paper.jar` from a shell whose own command line contains the same text; use a pattern that cannot match itself, or the harness.
- A teleport to integer coordinates puts the player at the block center (`tp A 10 64 10` gives `10.5 64 10.5`). Compare positions with that offset, or with a tolerance, or a correct plugin looks like a failure.
- The test server uses a fixed seed and `generate-structures=false`, so a flat world has no random structures that disturb block-based checks. Keep both when you change `server.properties`.
- Vanilla keeps changing the world while a scenario runs (random ticks: leaf decay, crop growth, fire spread; mob AI). For a block-state check, first run with `gamerule random_tick_speed 0` so only the plugin can change the blocks, then confirm once with the default value that the plugin still works when the vanilla process runs too. Report both.
- Operators bypass WorldGuard by default. Use non-operator bots for protection checks and a bot granted the plugin's bypass permission (LuckPerms) as the bypass control.
- Recommended wait values: poll every 25-50 ms for a condition, with an upper bound of 3 s for a command's answer and 10-30 s for something scheduled by the plugin; keep the 2.5 s settle after joining (chunks, sessions) and about 300 ms after a teleport. Use them as upper bounds only; return as soon as the condition holds.
- Waits are the main source of flakiness. Wait for an observable condition when you can; use fixed sleeps only for settling (chunks, scheduled tasks).
- If Gradle resolves from Maven Central only and Central is rate limited or blocked, add `https://repo.papermc.io/repository/maven-public/` (it proxies Central) as an extra repository in an init script (`--init-script`), not in the project, and state the deviation in the report.
- Some systems resolve Gradle dependencies unreliably through restricted proxies. If Gradle fails with HTTP 429 from Maven Central, retry after a short wait; if it keeps failing, or cannot resolve artifacts that curl can fetch, say so, build with an equivalent tool for verification, and state the deviation in the report.
- Natural events are hard to reproduce. Plant the conditions (for raids: job-site blocks plus villagers that have claimed them, a bad omen effect, non-peaceful difficulty; the raid omen effect command alone does not start a raid).
