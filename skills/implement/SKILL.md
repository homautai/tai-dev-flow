---
name: implement
description: Implement an approved ticket spec following the core coding rules plus the project's own rules — tests first where the project has a test project, build and run tests, record files changed and deviations in implementation-notes.md, then hand over to code-review. Use when the user asks to implement or code a ticket whose spec is approved (state.json.specApproved); for a ticket without an approved spec, use ticket-fetch / ticket-spec first.
argument-hint: "<JIRA-KEY>"
---

# Implement

Read `../../reference/core.md` first (path relative to this file; stop if it is missing: the plugin is installed incompletely), and `<plugin-root>/reference/testing.md` before running tests.

## Preconditions
- `spec.md` exists and `state.json.specApproved` is `true`. If not, stop and offer `ticket-spec`.
- Load the rules, **every file in full** (core.md, Coding rules):
  1. core: `<plugin-root>/rules/core/rule.md` and every file it lists;
  2. project: the `paths.rules` entry file and every file it lists (an entry file that lists no other file is the
     whole project set).
  Project rules override core Default rules, never core [Must] rules. `paths.rules` empty: work with the core
  alone and say so once. `paths.rules` set but its file or a listed file missing: **stop**, name what is missing
  and offer `setup-project` (Coding rules).
- Check the working tree (`git status`). If it has unrelated changes, ask before touching anything.
  Suggest the branch from `state.json.branch`, but create or switch branches only with the user's OK.

## Loop, per implementation-plan step
1. Find the closest existing example of the same kind of change in the codebase and follow its patterns.
2. If the project has a test project (or `tests.unitTestCommand` is set), write or extend the tests
   for this step first, and run them to see them fail for the expected reason. For a bug, the first test is the
   one that goes red on it (spec section 1a).
3. Make the change. Keep the diff focused on the spec. No drive-by refactors; list those as suggestions instead.
4. Build (`tests.buildCommand` or the detected command) and run the tests for this step; run the full test
   suite once before Finish.
5. Fix until both are green. If the spec is wrong or impossible, **stop and ask**. Do not silently change the
   contract. Record agreed changes as deviations and update `spec.md`.

## Local testing
Follow `testing` in `.dev-flow.json` (`<plugin-root>/reference/testing.md`): if the user runs the environment, list the prerequisites
and wait for "ready". Cases the user tested themselves are recorded as user-verified. Set `state.json.codeChangedAt`
whenever you change the ticket's code.

## Database
- Add migrations, seed data and SQL scripts the way the project already does.
- List anything that must be run manually on dev/qa in `implementation-notes.md`.

## Finish
1. Write `implementation-notes.md` from `<plugin-root>/templates/implementation-notes.md`: files changed, deviations, scripts to run on other
   environments, rules self-check.
2. Update `state.json` to `implemented`.
3. Run the `code-review` skill on the diff. **Gate:** show the findings and ask which to fix. Fix the
   agreed ones. For each Blocker/Major the user decides not to fix, record their reason in `review.md` and
   `implementation-notes.md`.
4. Next step: `api-test local` (or the next stage that applies, see core). **Never run `git commit` or
   `git push`:** after the local tests pass, `commit-draft` stages the files and drafts the message for the user.

**Done when:** the build and the full test suite are green, `implementation-notes.md` is written, `codeChangedAt`
and `stage` are updated, and every review finding has a decision.
