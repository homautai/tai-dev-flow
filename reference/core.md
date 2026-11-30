# tai-dev-flow — core rules (read by every skill)

`<plugin-root>` = the folder holding `.claude-plugin/` (two levels above any `skills/<name>/SKILL.md`).
It must contain `reference/`, `rules/`, `templates/` and `scripts/`. If a skill was installed on its own (no such folder two
levels up), stop and tell the user the plugin is installed incompletely. Never continue without these rules.
Scripts: `pwsh -NoProfile -File "<plugin-root>/scripts/<name>.ps1" …` (PowerShell 7), run from the repo root.

## Pipeline and gates
`ticket-fetch → ticket-clarify → ticket-spec ⏸ → implement → code-review ⏸ → api-test local → commit-draft ⏸
→ api-test dev → api-test qa → api-doc ⏸ → work-log ⏸`. ⏸ = stop until the user explicitly approves.
Writes on shared environments and anything the user must deploy are gates too.

Next skill from `state.json.stage` (stages recorded in `skipped` are passed over):

| `stage` | Next skill |
|---|---|
| no `state.json` | `ticket-fetch` |
| `fetched` | `ticket-clarify` (or small change mode, see `dev-flow`) |
| `clarified` | `ticket-spec` |
| `specified` | `implement` |
| `implemented` | `code-review` |
| `reviewed` | `api-test local` |
| `tested-local` | `commit-draft` until the ticket's commit exists, then `api-test dev` |
| `tested-dev` | `api-test qa` |
| `tested-qa` | `api-doc` |
| `documented` | `work-log` |
| `logged` | done; optionally `/tai-dev-flow:retro <KEY>` |

## Paths
- Project settings: `<repo>/.dev-flow.json`. If it is missing, stop and suggest `/tai-dev-flow:setup-project`;
  never pick folders yourself.
- `workspace` (chosen by the user) holds local-only work: `tickets/<KEY>/`, `API_test/<repo>/`, `cache/<repo>/`.
  `paths.tickets` and `apiTest.*` are relative to the workspace; `paths.rules`, `apiDocRules`, `commitRules`, `docs`
  to the repo. `paths.docs` lists the project's own documentation (knowledge base, glossary, ADRs).
  No `workspace` = everything relative to the repo (older setup). Scripts resolve paths themselves.
- Placeholders used by every skill: `<tickets dir>` = workspace + `paths.tickets`; `<cache dir>` =
  `<workspace>/cache/<repo>/`, or `<repo>/.dev-flow/cache/` without a workspace (git-ignored, never committed).
- Ticket folder `<tickets dir>/<KEY>/`: `ticket.md`, `questions.md`, `spec.md`, `implementation-notes.md`,
  `review.md`, `state.json`.

## state.json
- `stage` in order: `fetched, clarified, specified, implemented, reviewed, tested-local, tested-dev, tested-qa,
  documented, logged`. **Update `stage` when your stage ends** — timing is recorded automatically from it by hooks.
  Never write or estimate times yourself, never edit `timing.json`.
- Also: `specApproved`, `branch`, `codeChangedAt` (set it whenever you change the ticket's code),
  `tested.<env> = { at, by: "agent"|"user", passed, failed, cases, notes }` (stale if older than `codeChangedAt`).
- **Stages that do not apply** are skipped, never faked: an environment the project or ticket does not use
  (`apiTest.environments`, TC env columns), or API test and API doc for a ticket that adds or changes no endpoint
  (job, migration, script, refactor). Ask the user once, record `skipped = { "<stage>": "<reason>" }` in
  `state.json`, and move `stage` past them. Write how the change was verified instead (unit tests, a manual run)
  in `implementation-notes.md`.

## Safety (hard rules)
- **Secrets:** never print, log or paste tokens, passwords, client secrets or `Authorization` headers. Look at personal
  config only through `<plugin-root>/scripts/show-config.ps1` (masks secrets). Never ask for a secret in chat; name the file/field.
  Never put secrets in ticket files, logs, docs, commits or PRs.
- **Git:** never `git commit` / `git push`; `commit-draft` stages and drafts, the user commits. Branch changes need OK.
  The plugin's guard hook blocks both commands; if it does, hand the command to the user.
- **Databases:** never create, restore, attach or drop any database (temporary included). Never run scripts against a
  database without the user's OK. Missing environment → mark the test NOT RUN and say what is needed.
  The guard hook asks the user before `dotnet ef database update|drop`, `Update-Database`, `sqlcmd`, `Invoke-Sqlcmd`.
- **Deleting:** delete only files that are part of the ticket's code change, inside the repo. Never delete or "clean
  up" the workspace, ticket folders, API test files, caches, personal configs or anything outside the repo; never run
  `git clean`. A plugin hook blocks such commands — if blocked, do not work around it: tell the user what you
  wanted to delete and why, and let them do it.
- **Shared environments** (`apiTest.sharedEnvironmentsNeedConfirmation`, default dev/qa): GET is free; POST/PUT/PATCH/
  DELETE need one OK for the planned batch; record created ids.
- Report tests honestly: PASS / FAIL / PARTIAL (what is missing) / NOT RUN (why).

## Coding rules
Two layers, both read in full by `implement` and `code-review`:
1. **Core** (ships with the plugin, applies in every project): `<plugin-root>/rules/core/rule.md` and every file it lists.
2. **Project** (`paths.rules` and every file it lists): adds to the core and adapts it to the codebase.
Project rules override core **Default** rules, never core **[Must]** rules. Details in the core index.

## Reading code
Search only inside the current repo with `git grep -n "<pattern>" -- <path>` (or `rg`); exclude `bin/ obj/
node_modules/ dist/ packages/`; narrow first, widen only if needed; batch several searches in one command.

## Language
`language.conversation` to talk, `language.workNotes` for questions/spec/test logs, `language.apiDoc` for FE docs.
Code, identifiers and commit messages: English.

## More detail, only when a skill points you there
`<plugin-root>/reference/workspace.md` (setup, layout) · `<plugin-root>/reference/testing.md` (local testing, user-verified results) ·
`<plugin-root>/reference/tracking.md` (timing table, switches, feedback log).
