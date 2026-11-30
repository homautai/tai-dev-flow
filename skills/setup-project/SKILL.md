---
name: setup-project
description: One-time setup of the tai-dev-flow workflow in the current project — creates .dev-flow.json, personal credential and API-test config files from templates, git-ignore entries, and checks the project's coding rules (the plugin's core rules always apply). Run explicitly with /tai-dev-flow:setup-project; other dev-flow skills suggest it when .dev-flow.json is missing.
argument-hint: "(no arguments)"
disable-model-invocation: true
---

# Setup project

Read `../../reference/core.md` and `../../reference/workspace.md` first (path relative to this file; stop if it is missing: the plugin is installed incompletely).

Work through the checklist below in order. Ask one question at a time; propose a recommendation, but apply nothing
the user has not confirmed.
Show every file before writing it and write only after the user agrees.

## 0. Tooling check (first)
Run `pwsh -v`. Every script below needs PowerShell 7. If it is missing, tell the user how to install it
(`winget install Microsoft.PowerShell` on Windows, `brew install powershell` on macOS) and skip the steps that run
scripts until it is there.

## 1. Project root
Use the git root of the current folder. Confirm it with the user if it is not obvious.

## 2. `.dev-flow.json` (no secrets; personal by default, see step 5)
- If it exists: show it and ask what to change.
- Otherwise start from `<plugin-root>/templates/dev-flow.template.json` and fill it in:
  - Jira site URL and Bitbucket workspace. Infer them from `git remote -v`, existing scripts or docs when you can.
  - **Workspace: always ask, never assume.** Where should local-only work (tickets, API test files, cache) live?
    Show the options with the real paths of this machine:
    1. a folder **next to the repos**, shared by sibling repos, e.g. `<parent>/.dev-flow` (recommended when several
       repos belong to one product);
    2. a folder of the user's choice (any absolute path);
    3. inside this repo (`docs/…`, older setup; must then be git-ignored).
    If a sibling repo already has a `.dev-flow.json` with a workspace, propose reusing that same one.
    Write the answer to `workspace` (relative to the repo, or absolute). Then `paths.tickets` = `tickets` and
    `apiTest.*` = `API_test/<repo name>/...` (relative to the workspace). Create the folder only after
    the user confirms.
  - If the repo already has `docs/tickets/` or `docs/API_test/` from an older setup, offer to **move** them into the
    workspace (`mv -n`, show the list first, never overwrite), then remove their ignore lines.
  - API test log file names: keep the names the user already uses (`API-Test-Log*.md`, `API-Comments.md`).
  - Rules entry file: look for `.claude/rules/rule.md`, a coding or PR review guideline (`*GUIDELINE*.md`,
    `CONTRIBUTING.md`, `docs/**/coding*`), `CLAUDE.md` or `AGENTS.md`. Prefer a file this repo commits (step 6).
  - Project docs (`paths.docs`): look for a knowledge base, glossary or ADR folder (`docs/kb`, `docs/adr`,
    `GLOSSARY.md`, docs that `CLAUDE.md` / `AGENTS.md` point to), then confirm. Leave it empty if there are none.
  - Build and unit-test commands: detect them from the solution or `package.json`, then confirm.
  - Base branch for reviews (`git.baseBranch`): detect it (`git symbolic-ref refs/remotes/origin/HEAD`, or whether
    `develop` exists), then confirm.
  - **Local testing (`testing`):** who starts the database and app (the user, or the agent with which commands),
    what must be running before tests (`prerequisites`), and the unit-test command. The agent never
    creates databases, so do not ask about that.
  - Languages (`language.*`): English by default. Ask whether the user wants another language for the conversation
    and the work notes (questions, spec, test logs). API docs, code and commit messages stay in English.
  - Optional overrides: does the project have its own API-doc or commit rules? If so, set
    `paths.apiDocRules` / `paths.commitRules`. Otherwise leave them empty, and the plugin defaults apply.

## 3. Personal Atlassian credentials (never committed)
Check `~/.dev-flow/credentials.json` and the env vars `DEVFLOW_ATLASSIAN_EMAIL` / `DEVFLOW_JIRA_API_TOKEN` /
`DEVFLOW_BITBUCKET_API_TOKEN`.
- Missing: copy `<plugin-root>/templates/credentials.template.json` to `~/.dev-flow/credentials.json`
  and tell the user to fill it in. Give them the link to create API tokens. **Never ask for tokens in chat.**
- A legacy `<project>/.jira/config.json` exists: say it still works as a fallback, and offer to move it
  to the personal file so it stops living inside the project.
- Verify on a ticket key the user gives you, writing into the cache so no ticket folder is created:
  `pwsh -NoProfile -File "<plugin-root>/scripts/fetch-ticket.ps1" <KEY> -OutDir "<cache dir>/setup-check"`.

## 4. Personal API test config (never committed)
At `apiTest.configFile`. Inspect it only with `<plugin-root>/scripts/show-config.ps1`.
Each project has its own file, because URLs and login differ per project.
- Missing: copy `<plugin-root>/templates/config_swagger.template.json`. Ask for each environment's
  **API base URL** and **UI login URL**. These are not secret. Leave `tokenFrom`/`tokenKey` empty:
  `api-test` detects them at the first browser login.
- Already present in the legacy flat format (`baseUrl`, `baseUrl_dev`, `baseUrl_dev_UI`, …): keep it.
  The scripts read both formats.
- Explain how tokens get there: the user logs in through the agent's browser, and the token is saved
  by `save-token.ps1` (see the api-test skill, "Token").
- Check which browser tool this agent has. In VS Code / Antigravity, suggest Playwright MCP if it is
  missing (`npx @playwright/mcp@latest`).

## 5. Ignore personal files
Where to write the ignore lines:
- **Personal / local-only setup (default):** `.git/info/exclude`. It works like `.gitignore` but is never
  committed, so the team's repo is not touched.
- **Team setup (the team agreed to use the plugin):** the repo's `.gitignore`. That is a shared file, so
  the change must be committed by the user.

Ask which one, recommending `.git/info/exclude`. Make sure these lines exist there. Show the diff and get an OK before editing:
```
.dev-flow.json
.dev-flow/
.jira/config.json
.jira/cache/
# only for an in-repo setup without workspace:
# docs/tickets/
# docs/API_test/
```
If ticket docs / API test logs are local-only (step 2), add `paths.tickets` and the `apiTest` log, doc and config
paths to the same file.
If a secret file is **already tracked** (`git ls-files` shows it), warn the user clearly. They must
`git rm --cached` it **and rotate the secrets**, because they are in git history.

## 6. Coding rules
- The plugin's core rules (`<plugin-root>/rules/core/`) apply in every project. Project rules only hold what is
  specific to this codebase or differs from the core (a project rule overrides a core Default rule, never a
  [Must] one). Do not copy the core into the project.
- If the rules entry file exists, list the files it references and confirm they all exist.
- **Shared with the team?** Every dev who uses the plugin needs the same rules, so the entry file and every file it
  lists must be inside this repo and tracked by git (`git ls-files -- <path>`). If one points outside the repo
  (e.g. `../.claude/rules/rule.md`) or is untracked, warn the user that teammates will not have it, and offer:
  1. point `paths.rules` at a rules file the repo already commits (e.g. a PR review guideline); or
  2. copy the rules into `<repo>/.claude/rules/` (show the list, `cp -n`, never overwrite), set `paths.rules` to
     `.claude/rules/rule.md`, and suggest one line in `CLAUDE.md` / `AGENTS.md` pointing at it, so agents without
     the plugin follow the rules too. The user commits this on its own branch, not inside a ticket's commit.
  Avoid two copies that can drift: once the repo has the rules, removing the old copy is the user's call.
- If the project has no rules, `paths.rules` may stay empty: the core alone applies. Offer to draft project rules
  only for conventions the codebase follows that the core does not cover, marked DRAFT for the user to review.
  Do not invent rules the code does not follow.

## 7. Finish
Print a checklist with ✅/❌ for each item above, and the next step: `/tai-dev-flow:dev-flow <KEY>`.

**Done when:** every item has ✅, or ❌ with what is missing, and nothing was written without the user's OK.
