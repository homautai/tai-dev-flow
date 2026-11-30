---
name: dev-flow
description: Run or resume the full ticket workflow (fetch → clarify → spec → implement → review → API test local/dev/qa → FE API doc → work log) for a Jira key, continuing from the stage recorded in the ticket's state.json and stopping at each approval gate. Run explicitly with /tai-dev-flow:dev-flow KEY.
argument-hint: "<JIRA-KEY>"
disable-model-invocation: true
---

# Dev flow (orchestrator)

Read `../../reference/core.md` first (path relative to this file; stop if it is missing: the plugin is installed incompletely).

1. **Setup:** if `.dev-flow.json` is missing, stop and offer `/tai-dev-flow:setup-project`. Do not continue with guessed
   folders.
2. **State:** read `<tickets dir>/<KEY>/state.json`. Missing → the next stage is `ticket-fetch`.
3. **Status** (one screen):
   ```
   PROJ-123 — <title>
   ✅ fetched  ✅ clarified  ✅ spec (approved)  ▶ implement  ☐ review  ☐ test local  ☐ commit  ☐ test dev  ☐ test qa  ☐ api doc  ☐ log work
   Open questions: OQ2 (BA)    Last activity: 2026-10-20 14:05
   ```
   Test stages: `✅` agent-run, `✅👤` user-verified, `⚠️ stale` when `tested.<env>.at` is older than `codeChangedAt`,
   `➖` skipped (`state.json.skipped`).
   Commit is not stored in state: it is done when `git log --oneline --grep <KEY>` shows a commit and none of the
   files listed in `implementation-notes.md` have uncommitted changes (unrelated changes elsewhere do not count).
   Once the stage is past `tested-local` (or local was skipped), a missing commit makes `commit-draft` the next step.
4. **Continue:** look up the next skill in the table in core.md (Pipeline and gates), then read
   `<plugin-root>/skills/<that skill>/SKILL.md` and follow it in full. Read the file directly: `setup-project` and
   `work-log` cannot be auto-invoked. Skip stages that do not apply (core.md, state.json). After `work-log`,
   suggest `/tai-dev-flow:retro <KEY>` once; the user decides whether to run it.
5. **Gates:** stop at every gate in core.md and say exactly what you are waiting for.
6. **Retests:** when the ticket's code changes after a `tested-*` stage, mark those environments stale and say so.
   When the user says they tested something themselves, follow `<plugin-root>/reference/testing.md` (user-verified results).
7. **Jumps:** the user may jump to a stage ("test dev now"); allow it and point out skipped prerequisites.
8. **Small change mode** (other skills refer to it by this name): for a small fix the user may skip clarify/spec: write a 5-line `spec.md` (problem, fix,
   test cases). With their OK, set `> Status: APPROVED (small change, <date>)` in it, and `specApproved: true` and
   stage `specified` in `state.json` (otherwise `implement` refuses to start), then continue from `implement`.
9. **Time / tracking questions** ("how long did it take", "turn tracking off", "plugin log"): follow `<plugin-root>/reference/tracking.md`.

**Done when:** the status screen is shown and the next skill is finished, or you stopped at a gate and said exactly
what you are waiting for.
