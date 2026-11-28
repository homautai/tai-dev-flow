---
name: code-review
description: Review code changes against the project's coding rules index and the ticket spec — either the current branch diff or a Bitbucket pull request — and report findings with severity, file:line and the rule section violated. Use after implement, or when the user asks to review code, review a PR, or check a diff against the rules.
argument-hint: "[<repo> <pr-id>]"
---

# Code review

Read `<plugin-root>/reference/core.md` first (`<plugin-root>` = two folders above this file; if `reference/core.md` is not there, stop: the plugin is installed incompletely).

## What to review
- **No arguments:** the current branch vs its base, plus uncommitted changes. Base = `git.baseBranch` in
  `.dev-flow.json`; if empty, `develop` if it exists, else `main` (or `master`). Diff from
  `git merge-base HEAD <base>` and say which base you used.
- **`<repo> <pr-id>`:** run `pwsh -NoProfile -File "<plugin-root>/scripts/fetch-pr.ps1" <repo> <pr-id>`,
  then read the saved `.diff` and comments from the cache dir (`<workspace>/cache/<repo>/`). For a GitHub repo, use
  `gh pr diff <id>` and `gh pr view <id> --comments` instead. Skip issues an existing comment already raised,
  open or resolved. Raise one again only if it was marked resolved but the problem is still in the diff, and say so.

## How
1. Load the core rules (`<plugin-root>/rules/core/rule.md` and every file it lists), then the project's rules
   (`paths.rules` and every file it lists). Treat them as one checklist, section by section, and cite findings as
   `core C2.2` or `<project file> §2.2`. Do not skip a file because its name sounds unrelated. Project rules
   override core Default rules, never [Must]. `paths.rules` empty: review against the core alone and say so.
   `paths.rules` set but a file missing: stop and say what is missing; continue with the core alone only if the
   user explicitly asks, and say so in the result.
2. If a ticket workspace exists for this change, also check:
   - spec conformance: every AC and TC is covered, the API contract matches, nothing out of scope slipped in
   - `implementation-notes.md` deviations are justified
3. Look beyond the rules for real defects: null and edge handling, tenant isolation, N+1 queries,
   missing validation, transaction boundaries, breaking API changes.
4. Read the surrounding code before reporting. Only report what you have verified. Avoid style nitpicks
   that the rules do not ask for.

## Output
A table sorted by severity:

| # | Severity | File:line | Rule (file §) | Problem | Suggested fix |
|---|---|---|---|---|---|

Severity is one of: **Blocker** (bug, security, data loss), **Major** (rule violation with real impact), **Minor**, **Suggestion**.

- With a ticket context, save the table to `<tickets dir>/<KEY>/review.md` and set the stage to `reviewed`
  once every Blocker and Major is decided: fixed, or accepted by the user with the reason written next to it
  in `review.md`. Minors and Suggestions never block the stage.
- For your own changes in this session, offer to fix them. For a colleague's PR, draft the review
  comments but never post them yourself.
