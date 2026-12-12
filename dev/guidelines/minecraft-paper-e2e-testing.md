# Minecraft / Paper End-to-End Testing Guidelines

This document defines when and how OKOCRAFT projects run end-to-end (E2E) tests against a real Paper server with real Minecraft protocol clients.

It complements [Testing Guidelines](java-testing.md), which owns unit and lightweight integration tests, and the [Minecraft / Paper In-Game Test Planning](../skills/minecraft-paper-test-planning/SKILL.md) skill, which decides **what** to verify. The [Minecraft / Paper End-to-End Testing](../skills/minecraft-paper-e2e-testing/SKILL.md) skill describes **how** to run it.

The key words **MUST**, **SHOULD**, and **MAY** have the same meaning as in the Testing Guidelines.

## 1. When to use E2E tests

E2E tests are slow and environment-heavy. Use them only for behavior that a lighter test cannot prove, which matches [Testing Guidelines §7.3](java-testing.md): plugin lifecycle, connected players, behavior spanning ticks, real entity or world state, and integration between plugins.

- A behavior that is deterministic outside a server MUST be covered by a unit or lightweight integration test instead.
- Compile-time compatibility alone is not a reason to run an E2E test.
- E2E tests SHOULD be run before a release, after changes to code paths that touch the platform, and for Minecraft/Paper updates that the planning skill marks as relevant. They are not part of the normal `test` task.

## 2. Separate planning from execution

Planning and execution are different activities and SHOULD be kept apart:

1. **Planning** produces observable viewpoints and operations (`VP-xxx`, `OP-xxx` in `TESTING.md`). It needs repository knowledge, not a running server.
2. **Execution** builds the environment, turns operations into executable scenarios, runs them, and reports what was observed.

Execution MUST start from planned operations. If `TESTING.md` is missing or stale, run the planning skill first, or state explicitly which ad-hoc viewpoints were used.

## 3. Evidence rules

An E2E result is only as good as the evidence behind it.

- A check MUST assert on what a client or the server actually produced: received chat or system messages, received packets, server log lines, entity or player state read back from the server. Building the plugin, reading code, or seeing a command succeed is not a pass.
- Every recorded result MUST carry its evidence (the observation, not a restatement of the expectation).
- Negative behavior ("this must NOT be delivered") MUST be paired with a control that shows the observation channel works, for example the same action outside the protected area.
- Compare with the platform's own behavior when the plugin claims to reproduce it (for example run the same scenario without the plugin).
- A result is `PASS`, `FAIL`, or `UNVERIFIED`. Anything not run, or run in a way that cannot support the claim, is `UNVERIFIED` with the reason. Never report it as `PASS`.
- Distinguish what was verified at the protocol or event level from what was seen on a real client. Headless bots cannot verify rendering.

## 4. Environment rules

- The test server runs with `online-mode=false`. It MUST bind only to a loopback address and MUST NOT be exposed. The shared harness refuses to start otherwise.
- Test-only plugins (such as the E2E helper) MUST NOT be installed on production servers.
- Every scenario SHOULD start from a fresh world and plugin data so results do not depend on earlier runs. Persistence checks restart the server on purpose and stop it gracefully.
- Use the real command and permission path for configuration under test (for example the plugin's own commands run by an operator bot) when that path is what users rely on. Use console commands and the helper plugin only to set up conditions.
- Pin and record the Minecraft, Paper, Java, dependency, and client versions used.

## 5. Protocol client limits

Bot libraries lag behind Minecraft releases. When a bot library does not support the server version, a supported client version MAY connect through a protocol translation layer (ViaVersion and ViaBackwards). If so:

- the report MUST state the translation and that client-visible behavior may differ from a native client;
- results that depend on translated data (for example packet shapes) SHOULD be cross-checked on the newest server version the bot supports natively when practical.

## 6. Reporting and follow-up

A report MUST include the tested commit, the environment and versions, per-check `PASS` / `FAIL` / `UNVERIFIED` with evidence, the commands or scenarios executed, defects found with reproduction steps and logs, and every `UNVERIFIED` item with its reason. The skill provides a template.

For a defect:

- report reproduction steps, evidence, suspected cause, and a minimal fix;
- verify a proposed fix on a scratch copy (rerun the failing scenario and a control) before presenting it as working;
- do not push, open pull requests, merge, or release without an explicit request.

Durable lessons (new viewpoints, unreliable operations, platform pitfalls) go back into `TESTING.md` through the planning skill's Maintenance workflow, not into the report.

## 7. Shared tooling

The reference tooling (TypeScript, mineflayer) and the helper plugins live in [okocraft/public-ops `paper-e2e`](https://github.com/okocraft/public-ops/tree/main/paper-e2e) and are used as the package `@okocraft/paper-e2e` (the `paper-e2e` CLI). Projects MUST use it instead of building their own harness, and SHOULD propose improvements there. Do not copy the harness into a repository.

The helper plugins are test-only. The Paper one is Paper-only, so a Paper run does not establish Folia safety (see [Paper and Folia Scheduling and Threading](paper-folia-scheduling-and-threading.md)).

## 8. Repository layout

A repository that has E2E tests keeps them in `e2e/` and nowhere else:

- `e2e/e2e.config.json` declares what runs. The Minecraft version of a Paper plugin (or the Velocity version of a proxy plugin) MUST come from the repository's version catalog (`{ "fromCatalog": "../gradle/libs.versions.toml#paper" }`), so the E2E environment cannot drift from the version the plugin compiles against and Renovate bumps one place. The plugin jars default to what the repository's own Gradle build produced (`../build/libs/*.jar`).
- `e2e/<id>.scenario.ts` holds one scenario per planned operation, named after its `TESTING.md` ID in lower case (`bt-003.scenario.ts`); the scenario `id` is that ID unchanged. `support.ts` holds helpers about the plugin's domain only.
- A repository installs nothing for the tooling: the version it was written for is `paperE2e` in `e2e/e2e.config.json` (Renovate updates it; the shared E2E workflow downloads and verifies that release), so there is no `package.json`, lockfile, `tsconfig.json` or `.gitignore` to maintain. `paper-e2e init` creates the folder and never overwrites a file.
- Reports and downloads go to `e2e/.e2e/` (ignored by Git).

`paper-e2e run` prepares the server, runs every scenario on a fresh server and writes the report (the commit, the Paper/Velocity builds, Java, the client protocol and a checksum of every installed jar are recorded for you; do not retype them). Dependencies other than the plugin under test are declared in the config, a download needs its SHA-256.

## 8a. Code quality of scenarios

`paper-e2e check` (formatter, linter with the scenario rules, types, plan) MUST pass before a scenario change is committed; the shared workflow runs it before the scenarios. Its rules are described in the package README and are not repeated here. What it cannot enforce, scenarios MUST follow:

- Every pass criterion of the plan item maps to at least one named expectation, worded as what a player or operator observes. An expectation that only mirrors the implementation is not one.
- A "must not happen" check has a stated observation window (`t.pause(ms, reason)`, with the number named and its source in a comment) and a positive control in the same scenario (§3).
- A wait is named by what it waits for: use `act`/`settle`/`waitUntil`, or `t.pause` for game time. A longer pause is never the fix for a flaky check; find the condition to wait for.
- `expectedErrors` entries state why the error is part of the behavior under test (`because`).
- A failure in setup is an abort or `UNVERIFIED`, never a pass. Do not catch an error to make a scenario continue.
- Never edit `TESTING.md` or a scenario's expectation to make a test pass: change it only when the plan was wrong, and say so in the commit.
- A scenario file contains one scenario; its helpers are plugin-domain functions in `support.ts`. Do not copy harness code, and do not wrap harness calls in repository helpers that only rename them.
- Comments explain a non-obvious reason (why a pause is that long, why a world is created that way), not what the next line does.

## 9. Showing that a check can fail

A check that has never failed proves nothing, and a scenario that passes on the first run is the most likely one to be wrong. Before a new scenario is relied on:

- **Control run.** Run it once with `paper-e2e run --control` (the plugin under test is not installed). The checks that prove the plugin's behavior MUST fail there, and the checks of the platform's own behavior (the controls inside the scenario) MUST still pass. The report says it is a control run.
- **Mutation.** For a negative or timing check that a control run cannot show (a cooldown, a permission test), break the plugin on purpose in a scratch copy (remove the cooldown, grant the permission) and confirm that exactly the check for that rule fails. Never commit the mutation.
- A negative check ("must not be delivered") MUST sit next to a positive control in the same scenario (§3). The control run and mutation do not replace it.

## 10. Velocity

A proxy plugin is tested with `platform: "velocity"`: a Velocity proxy with the plugin under test, plain Paper backends for the players to stay on (declared per scenario, `backends: ["hub", "game"]`; the first one is where players join), and bots connected to the proxy. The scope is a plugin that works on the proxy alone. A plugin that needs its Paper half, or a Paper plugin and a Velocity plugin working together, is outside the shared tooling for now: say so in the report and mark what was not run `UNVERIFIED`.

Observe a proxy plugin through what the bot received (chat, kick reasons), where the proxy says the player is (`env.serverOf`), and the proxy and backend logs. Plugins may register their commands late; wait for the command (`env.waitForCommand`) instead of sleeping.

## 11. When to run it

E2E tests are not part of `./gradlew check`. Before a release, a person starts the repository's `e2e` workflow (`workflow_dispatch`, calling the shared `okocraft/workflows` `paper-e2e.yml`), and the report (job summary and artifact) is checked and referred to in the release notes. A failed or `UNVERIFIED` result is not a reason to skip the release by itself: decide it explicitly. Agents run `paper-e2e run` locally after a change to a code path that touches the platform (§1).

## 12. Review checklist

- [ ] The E2E test covers behavior that a lighter test cannot prove.
- [ ] Scenarios trace back to `OP-xxx` / `VP-xxx` (or the ad-hoc viewpoints are stated).
- [ ] Every result has evidence; negative checks have a control, and a new scenario was shown to fail (control run or mutation, §9).
- [ ] Items that were not run are `UNVERIFIED` with a reason.
- [ ] The server is loopback-only; versions and any protocol translation are recorded in the report.
- [ ] The scenarios are in `e2e/`, named after their plan items, the versions come from the version catalog, and the tooling is not copied.
- [ ] `paper-e2e check` passes, and §8a holds where it cannot be checked mechanically.
- [ ] No push, pull request, or release was made without an explicit request.
