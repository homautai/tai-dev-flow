---
name: code-review
description: Review code changes on two separate axes — the core and project coding rules, and the ticket spec — for the current branch diff or a Bitbucket/GitHub pull request, reporting each finding with severity, file:line and the rule or spec line it breaks. Use after implement, or when the user asks to review code, review a PR, or check a diff against the rules.
argument-hint: "[<repo> <pr-id>]"
---

# Code review

Read `../../reference/core.md` first (path relative to this file; stop if it is missing: the plugin is installed incompletely).

## What to review
- **No arguments:** the current branch vs its base, plus uncommitted changes. Base = `git.baseBranch` in
  `.dev-flow.json`; if empty, `develop` if it exists, else `main` (or `master`). Diff from
  `git merge-base HEAD <base>` and say which base you used.
- **`<repo> <pr-id>`:** run `pwsh -NoProfile -File "<plugin-root>/scripts/fetch-pr.ps1" <repo> <pr-id>`,
  then read the saved `.diff` and comments from `<cache dir>`. For a GitHub repo, use
  `gh pr diff <id>` and `gh pr view <id> --comments` instead. Skip issues an existing comment already raised,
  open or resolved. Raise one again only if it was marked resolved but the problem is still in the diff, and say so.

Confirm the diff is not empty before anything else; an empty diff means a wrong base or nothing to review.

## Sources
1. **Rules:** the core rules (`<plugin-root>/rules/core/rule.md` and every file it lists), then the project's rules
   (`paths.rules` and every file it lists). Project rules override core Default rules, never [Must].
   `paths.rules` empty: use the core alone and say so. `paths.rules` set but a file missing: stop and say what is
   missing; continue with the core alone only if the user explicitly asks, and say so in the result.
2. **Spec:** with a ticket workspace, `spec.md` (AC, TC, API contract, scope) and the deviations in
   `implementation-notes.md`. Without one, say there is no spec and skip that axis.

## Two axes, reviewed separately
- **Rules:** go through the rules file by file as a checklist, including files whose names sound unrelated.
  Also look for real defects no rule names: null and edge handling, tenant isolation, N+1 queries, missing
  validation, transaction boundaries, breaking API changes. Leave out what the repo's analyzers or
  `dotnet format` already enforce; the build reports those itself. Report style only where a rule asks for it.
- **Spec:** every AC and TC is covered, the API contract matches `spec.md`, nothing out of scope slipped in, and
  each deviation is justified. Quote the spec line each finding is about.

If sub-agents are available, review the two axes in parallel, each with the diff and only its own sources.
Report only what you have verified by reading the surrounding code.

## Output
Two sections, kept apart so one axis cannot hide the other:

```
## Rules
| # | Kind | Severity | File:line | Rule | Problem | Suggested fix |

## Spec
| # | Severity | AC / TC / spec line | File:line | Problem | Suggested fix |
```
- **Kind:** **Violation** (breaks a written rule; cite it as `core C2.2` or `<file> §2.2`) or **Judgement** (a
  defect or smell no rule names; word it as "possible …").
- **Severity:** **Blocker** (bug, security, data loss), **Major** (real impact), **Minor**, **Suggestion**.
- Sort each table by severity. End with one line: the number of findings per section and the worst one in each.

## After the review
- With a ticket context, save both sections to `<tickets dir>/<KEY>/review.md` and set the stage to `reviewed`
  once every Blocker and Major is decided: fixed, or accepted by the user with the reason written next to it
  in `review.md`. Minors and Suggestions never block the stage.
- For your own changes in this session, offer to fix them. For a colleague's PR, draft the review comments and
  leave posting to the user.

**Done when:** both sections are shown (or the Spec axis is reported as skipped), `review.md` is saved when there
is a ticket, and every Blocker/Major has a decision before `stage` becomes `reviewed`.
