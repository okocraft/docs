---
name: minecraft-paper-e2e-testing
description: Run end-to-end tests of a Minecraft/Paper plugin against a real Paper server with real protocol clients (mineflayer bots), starting from the plugin's planned test operations, and report evidence-based PASS/FAIL/UNVERIFIED results. Use after planning with minecraft-paper-test-planning, or when asked to verify a plugin or a Minecraft/Paper update in a running server.
---

# Minecraft / Paper End-to-End Testing

Use this skill to **execute** in-game checks automatically: build a Paper test environment, connect bots over the real Minecraft protocol, run scenarios, and report what was observed. It does not decide what to test; that comes from planned operations (`OP-xxx` in the target repository's `TESTING.md`, or the prefix that file uses, such as `BT-xxx`; produced by [Minecraft / Paper In-Game Test Planning](../minecraft-paper-test-planning/SKILL.md)).

Read the [E2E Testing Guidelines](../../guidelines/minecraft-paper-e2e-testing.md) first. They define when E2E is appropriate, the evidence rules, and the safety rules that this skill applies.

Tooling is the package `@okocraft/paper-e2e` (the `paper-e2e` CLI; source and README in [okocraft/public-ops `paper-e2e`](https://github.com/okocraft/public-ops/tree/main/paper-e2e)). A repository with E2E tests has an `e2e/` folder that pins it; do not copy the harness into the repository.

## Principles

- **Evidence over assertion.** A check passes only on something a client or the server produced. Never report a check as passed because it was planned, built, or reviewed.
- **Controls for negatives.** A "must not be delivered" check needs a control proving the observation channel works.
- **`UNVERIFIED` is a valid result.** Report what could not be run and why. Do not widen what a result proves.
- **Loopback only.** The test server is unauthenticated (`online-mode=false`). The harness refuses non-loopback binding; never work around it.
- **Do not publish without being asked.** Reproduce, diagnose, and propose a verified fix; push, open pull requests, merge, or release only on explicit request.
- **Suspected bugs are held, not encoded.** Never write a check that passes by conforming to behavior that looks like a bug; write the case under `## Held cases (suspected bugs)` in `TESTING.md` with its evidence and report it (guideline §2a). Permissions are tested with LuckPerms, never with `op`.
- **Pipeline order** when a repository gets E2E for the first time: analysis, independent review, cases, independent review, scenarios, code review, simplification, pull request (guideline §2a).
- Continue with the checks that can run when something in the environment fails. State exactly what was and was not confirmed.

## Stages

Run the stages in order. Each stage has a reference; read it when you reach the stage.

| Stage | Goal | Output | Reference |
| --- | --- | --- | --- |
| 0. Inputs | Know what to verify | Operations to run, target commit, versions | below |
| 1. Environment | `e2e/` exists and `paper-e2e run` works (Paper or Velocity, helper plugin, bots) | `e2e/e2e.config.json` | [`environment.md`](references/environment.md) |
| 2. Scenarios | Turn operations into executable scenarios | One scenario per operation, with controls | [`scenarios.md`](references/scenarios.md) |
| 3. Execution | Run scenarios, show they can fail, collect evidence | `e2e/.e2e/report/` (`report.md`, `results.json`, logs) | [`environment.md`](references/environment.md) |
| 4. Report | Present results and defects honestly | Report following the template | [`report-template.md`](references/report-template.md) |

### Stage 0 — Inputs

1. Read the target repository's `TESTING.md` (`CB`, `DP`, `VP`, `OP`). If it is missing or stale, run the planning skill first, or tell the user which ad-hoc viewpoints you are using instead.
2. Record the target commit SHA (`git rev-parse HEAD`) and what changed.
3. Decide which operations to run: all baseline operations before a release, or only those affected by the change or by a Minecraft/Paper update.
4. Resolve ambiguities with the user instead of guessing when they change what is tested: target Minecraft/Paper version, plugins that must be present together, whether Folia matters (the helper plugin is Paper-only).

### Stage 1 — Environment

If the repository has no `e2e/` folder, run `paper-e2e init` (see [`environment.md`](references/environment.md)); otherwise read `e2e/e2e.config.json`. Build the plugin the way its repository documents (`./gradlew build`), then `paper-e2e run` prepares everything else: the Paper (or Velocity) build the project compiles against, the helper plugin, protocol translation and the declared dependencies. The report records every version and checksum, so do not retype them. Check that a smoke scenario (the plugin enables, a player can join) passes before writing more, and that `paper-e2e check` passes on what exists.

### Stage 2 — Scenarios

Map each operation to a scenario as described in [`scenarios.md`](references/scenarios.md): one plan item, one file named after it (`BT-003` → `bt-003.scenario.ts`), in `e2e/`. For each item:

1. Read its Setup, Operation and Pass criteria and its `Covers:` line.
2. Start from the template of `paper-e2e init` or the example in `scenarios.md`: Setup → `setupCommands`/`files`/the start of `run`, each Operation action → a `t.step`, each Pass criterion → a named entry of `expect`.
3. Run `paper-e2e check --fix` until it passes, then `paper-e2e run --only <id>`, then `paper-e2e run --control --only <id>`.

If the plan lacks the item a scenario needs (for example the baseline `OP-000`), add it to `TESTING.md` first: the linter requires every scenario `id` to be a plan item.

### Stage 3 — Execution

Run each scenario on a fresh server (`paper-e2e run`, `--only <id>` to re-run). A scenario that throws is a `FAIL`; investigate whether the plugin or the scenario is wrong before reporting. Repeat a failing scenario once with logging before concluding. Do not retry until it passes.

A crashed scenario does not count as one whose check failed: under `--control` every scenario needs a real failing check, and the plugin's own commands in `setupCommands` crash the scenario there (the plugin is not installed), so keep them out of `setupCommands`.

Show that each new scenario can fail: run `paper-e2e run --control` once (the plugin under test is not installed; its checks must fail and its controls must pass), and use a mutation of the plugin in a scratch copy for rules that a control run cannot show (see the guideline, "Showing that a check can fail").

### Stage 4 — Report

Write the report with [`report-template.md`](references/report-template.md). Include versions, protocol translation, evidence, defects with reproduction steps, and every unverified item with its reason. For defects, give a suspected cause and a minimal fix; verify the fix on a scratch copy before saying it works. Feed durable findings back into `TESTING.md` through the planning skill's Maintenance workflow.

## Completion Conditions

- Every executed operation has a result with evidence, and negatives have controls.
- Anything not run is listed as `UNVERIFIED` with the reason.
- Versions, the target commit, and any protocol translation are recorded.
- No code was pushed and no pull request was opened unless the user asked.
