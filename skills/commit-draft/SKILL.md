---
name: commit-draft
description: Stage the ticket's changes and draft a Conventional Commits message in English (type(scope) subject ≤50 chars, imperative, bullet body, no names or attribution) for the user to commit themselves — never runs git commit or git push. Use when the user asks to commit, write a commit message, or after api-test local passes.
argument-hint: "[<JIRA-KEY>]"
---

# Commit draft

Read `<plugin-root>/reference/core.md` first (`<plugin-root>` = two folders above this file; if `reference/core.md` is not there, stop: the plugin is installed incompletely).

Then read **`references/commit-instructions.md`**. These are the rules. If `paths.commitRules` is set in
`.dev-flow.json`, read that file too. Where the two differ, the project's file wins.

## Hard rule
**Never run `git commit` or `git push`.** This applies even if the user says "commit". Committing and
pushing are always the user's action. This skill stops after `git add` and the drafted message.

## Steps
1. Run `git status` and `git diff`. Separate the ticket's changes from unrelated ones. Never stage:
   - secrets or personal config (`config_swagger.json`, `credentials.json`, `.jira/config.json`)
   - caches and workspace files (`.dev-flow/`, `.jira/cache/`, ticket folders, API test logs)
   - local scratch files

   If such a file shows up as untracked, suggest a `.gitignore` entry.
   If one file mixes the ticket's changes with unrelated ones, do not stage it whole and do not run `git add -p`
   (it is interactive). Show the unrelated hunks and let the user stage that file themselves.
2. Show the list of files you intend to stage, and ask if unsure. Then `git add` exactly those files.
3. Draft the message:
   - `<type>(<scope>): <short description>`. Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
   - English only. Imperative mood. No trailing period. First line ≤ 50 characters (count it).
   - Scope: the module or area. Put the ticket key in the body (e.g. `Refs: PROJ-123`), unless the project's rule says otherwise.
   - Body: bullet points when there is more than one change.
   - **No names, co-author or attribution lines.**
   - **Breaking change** (an endpoint's contract changes incompatibly, or the spec / `api-doc` flags one): add `!`
     before the colon (`feat(orders)!: ...`, the `!` counts toward the 50 characters) and a footer
     `BREAKING CHANGE: <what consumers must change>`.
4. If the changes mix unrelated concerns, propose splitting them into several commits, each with its own file list and message.
5. Save the message to `<cache dir>/COMMIT_MSG-<KEY>.txt`. The cache dir (`<workspace>/cache/<repo>/`, or
   `.dev-flow/cache/` without a workspace) is outside the repo or git-ignored, so the file is never staged.
   Show the message in a code block, plus the command for the user to run:
   ```
   git commit -F "<cache dir>/COMMIT_MSG-<KEY>.txt"
   ```
6. If a ticket workspace exists, note the drafted commit in `implementation-notes.md`.
