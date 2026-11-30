# tai-dev-flow

A Claude Code plugin that takes a backend developer from a Jira ticket to a hand-off the frontend can build on:
clarified requirements, an approved spec, code that follows your coding rules, API tests on every environment, and
FE-facing API docs. Built for .NET / C# backends that use Jira Cloud and Bitbucket or GitHub.

## Quick start

1. Install (needs Claude Code and PowerShell 7):
   ```bash
   claude plugin marketplace add homautai/tai-dev-flow
   claude plugin install tai-dev-flow@tai-dev-flow
   ```
2. Once per repo: `/tai-dev-flow:setup-project`
3. For a ticket: `/tai-dev-flow:dev-flow PROJ-123`. It shows where the ticket stands and continues from there.

## Principles

- **You approve, the agent works.** The flow stops at every ⏸ gate: spec, review findings, commit, writes on
  shared environments, API doc, work log.
- **Hard rules are enforced, not only written.** The agent never commits, pushes or applies database changes; a
  hook blocks or asks you ([Safety hook](#safety-hook)).
- **One rule set, two layers.** Core coding rules ship with the plugin (Microsoft C# conventions, security, data,
  API design); each project adds its own rules on top ([Coding rules](#coding-rules)).
- **Facts before questions.** The agent reads the code and the project docs, and asks you only for decisions, in
  numbered rounds with a recommended answer.
- **Everything is written down.** Each ticket keeps its questions, spec, notes, review, test logs and timing in one
  folder, so any session, or a teammate, can pick it up.

## The flow

```
setup-project          (once per project)
ticket-fetch
ticket-clarify         small ticket? → small change mode: 5-line spec, straight to implement
ticket-spec        ⏸
implement
code-review        ⏸
api-test local
commit-draft       ⏸   you commit / push / deploy
api-test dev
api-test qa
api-doc            ⏸
work-log           ⏸
retro                  optional: what to improve in the plugin and rules
```

⏸ = stops and waits for your approval. `dev-flow <KEY>` runs or resumes the whole chain.

| # | Step | What happens | Output | Waits for you |
|---|---|---|---|---|
| 0 | setup-project | Once per repo: asks where the workspace lives, writes `.dev-flow.json`, git excludes, testing mode, checks rules, docs and credentials | `<repo>/.dev-flow.json` | Answers to setup questions |
| 1 | ticket-fetch | Pulls the Jira ticket (description, AC, comments, links) | `tickets/KEY/ticket.md`, `state.json` | – |
| 2 | ticket-clarify | Asks numbered rounds of questions (Q1…Qn, each with a recommended answer) until every decision is made; offers small change mode for tiny tickets | `tickets/KEY/questions.md` (D# decisions, OQ# open questions) | Your answers |
| 3 | ticket-spec | Investigates bugs with a reproducible loop (with your OK), writes scope, AC, API contract, DB changes, plan, numbered test cases | `tickets/KEY/spec.md` | ⏸ Approve the spec |
| 4 | implement | Codes the approved spec with the core + project rules, tests first where possible, builds and runs tests; never commits | Code changes, `tickets/KEY/implementation-notes.md` | – |
| 5 | code-review | Reviews the diff on two separate axes, rules (core + project) and spec, by severity with file:line | `tickets/KEY/review.md` | ⏸ Choose which findings to fix |
| 6 | api-test local | Runs the spec's test cases against your local API (or records your own results if you test yourself) | API test log (local), `API_test/<repo>/` | – |
| 7 | commit-draft | Stages the ticket's files and drafts a Conventional Commits message | Staged files + message | ⏸ You commit, push, deploy |
| 8 | api-test dev | Same test cases on dev; writes on shared data need one OK per batch | API test log (dev) | OK for write batches |
| 9 | api-test qa | Same on qa | API test log (qa) | OK for write batches |
| 10 | api-doc | Writes the FE-facing API comment (full URLs, annotated request, real response, errors, notes for FE) | API comments file (draft) | ⏸ You post it to Jira |
| 11 | work-log | Logs time on the Jira ticket, suggesting the measured active time | Jira worklog | ⏸ Confirm hours |
| 12 | retro | Optional: looks back at the ticket and proposes improvements to the plugin, rules and setup | Plugin feedback log | Choose what to record |

Paths are inside your workspace. Steps that don't apply are skipped (e.g. no API change → no api-test / api-doc).
Timing per step is recorded automatically in `timing.json`.

## Skills

"You" = only when you type the command. "You or the agent" = the agent may also start it when your request fits,
e.g. "fetch PROJ-123", "test dev", "review my changes".

| Skill | Command | Started by | What it does |
|---|---|---|---|
| setup-project | `/tai-dev-flow:setup-project` | You | One-time project setup: `.dev-flow.json`, personal configs, git excludes, rules and docs check |
| dev-flow | `/tai-dev-flow:dev-flow PROJ-123` | You | Shows where a ticket stands and continues from the next stage |
| ticket-fetch | `/tai-dev-flow:ticket-fetch PROJ-123` | You or the agent | Jira ticket → `<workspace>/tickets/PROJ-123/ticket.md` |
| ticket-clarify | `/tai-dev-flow:ticket-clarify PROJ-123` | You or the agent | Numbered rounds of questions → `questions.md` (D# decisions, OQ# open questions) |
| ticket-spec | `/tai-dev-flow:ticket-spec PROJ-123` | You or the agent | `spec.md`: scope, AC, API contract, DB, plan, test cases (TC#), needs your approval |
| implement | `/tai-dev-flow:implement PROJ-123` | You or the agent | Codes an approved spec using the core rules + the project's rules, tests first where possible |
| code-review | `/tai-dev-flow:code-review` or `... my-api 123` | You or the agent | Reviews the branch diff or a Bitbucket / GitHub PR on two axes: rules and spec |
| api-test | `/tai-dev-flow:api-test dev PROJ-123` | You or the agent | Runs the spec's test cases against real APIs, appends to `API-Test-Log_<env>.md` |
| commit-draft | `/tai-dev-flow:commit-draft PROJ-123` | You or the agent | Stages the files and drafts a Conventional Commits message; you commit and push |
| api-doc | `/tai-dev-flow:api-doc PROJ-123` | You or the agent | FE API comment per the API documentation rules (scope, full URLs, annotated request + enum tables, real response, exact errors, Notes for FE), draft only |
| work-log | `/tai-dev-flow:work-log PROJ-123 2h` | You | Logs work on **one Jira ticket** after you confirm |
| retro | `/tai-dev-flow:retro PROJ-123` | You | Proposes improvements to the plugin, rules and setup; records the accepted ones in the feedback log |
| timekeeper-log | `/tai-dev-flow:timekeeper-log 2026-09` | You | Only for teams that log time in Timekeeper with leave in SRM: a **whole month**, tickets from Jira, leave and holidays from SRM, every workday filled to `workday.hours`, posted through your logged-in browser |

## Requirements

- **Claude Code.** The skills are plain `SKILL.md` files, so agents with Agent Skills support (Antigravity, GitHub
  Copilot) can use them too, but without the hooks.
- **PowerShell 7** (`pwsh`) for the scripts and hooks: `winget install Microsoft.PowerShell` /
  `brew install powershell`.
- **Jira Cloud** API token; **Bitbucket** API token for PR reviews (GitHub PRs use `gh`). Optional: the Atlassian
  Rovo MCP connector.
- **A browser tool** for API logins: the Claude app's built-in browser, or Playwright MCP in VS Code / Antigravity.
- The core coding rules are written for **.NET / C#**. Other stacks get the language-neutral rules (security,
  correctness, performance, architecture, API conventions) plus their project's own rules.

## Install and update

```bash
claude plugin marketplace add homautai/tai-dev-flow
claude plugin install tai-dev-flow@tai-dev-flow
```

Update to the latest version, then restart Claude Code:
```bash
claude plugin update tai-dev-flow@tai-dev-flow
```
Each developer updates on their own machine. What changed: [CHANGELOG.md](CHANGELOG.md).

Local development (no install):
```bash
claude --plugin-dir "D:\tai-dev-flow"
```

## Using it in a team

Each developer installs the plugin and runs `/tai-dev-flow:setup-project` once per repo ([Quick start](#quick-start)).

| Shared: inside the repo, committed | Personal: never committed |
|---|---|
| Project coding rules (`paths.rules` and the files it lists), read on top of the plugin's core rules | `~/.dev-flow/credentials.json` (Jira / Bitbucket API tokens) |
| Project docs the agent reads before asking (`paths.docs`: knowledge base, glossary, ADRs) | `config_swagger.json` (API URLs, bearer tokens) |
| A line in `CLAUDE.md` / `AGENTS.md` pointing at the rules, for agents without the plugin | The workspace (tickets, API test logs, cache) |
| Optional: `.dev-flow.json`, once the whole team uses the plugin | `~/.dev-flow/timekeeper.json` |

- **Core rules come with the plugin**, so every developer gets the same baseline in every project.
- **Project rules must live in the repo.** Rules kept outside the repos (e.g. a `.claude/rules/` in a parent folder)
  exist on one machine only. `setup-project` warns about it, and `implement` / `code-review` stop when a configured
  project rules file, or a file it lists, is missing.

## Safety hook

A `PreToolUse` hook (`scripts/hooks/guard.ps1`) turns the hard rules into checks Claude cannot skip. It is always on.

| Command | What happens |
|---|---|
| `git commit`, `git push` (any options) | Blocked: you commit and push yourself; `commit-draft` gives you the command |
| `dotnet ef database update/drop`, `Update-Database`, `Drop-Database`, `sqlcmd`, `Invoke-Sqlcmd` | You are asked to allow or refuse it |
| `git clean`; recursive deletes of a workspace, a `.dev-flow` folder, a parent path, an absolute path outside the repo, or outside a git repo | Blocked: Claude has to ask you instead |

Hooks run in Claude Code and need PowerShell 7. In other agents (Antigravity, Copilot) the same rules apply as
written instructions only.

## Automatic tracking

The plugin ships Claude Code hooks (`hooks/hooks.json`) that time each ticket stage from the real clock and count
your turns, writing `<workspace>/tickets/KEY/timing.json`. Nothing to call by hand. Turn it off when you no longer need it:

```
pwsh -File <plugin>/scripts/tracking.ps1 off            # all projects, for you
pwsh -File <plugin>/scripts/tracking.ps1 off -Project   # this project only
```
Or just ask Claude to turn tracking off.

## Coding rules

| Rule | File | Project override (`.dev-flow.json`) |
|---|---|---|
| Coding rules (core baseline, every project) | `rules/core/rule.md` + the files it lists | `paths.rules` adds project rules on top |
| API documentation | `skills/api-doc/references/api-documentation.md` | `paths.apiDocRules` |
| Commit messages (Conventional Commits, English, never commit/push) | `skills/commit-draft/references/commit-instructions.md` | `paths.commitRules` |

Core coding rules are the minimum every project follows, based on Microsoft's C# coding conventions and .NET design
guidelines. A project's own rules (`paths.rules`) add to them and may override a core **Default** rule; core
**[Must]** rules (security, user-run database changes, proto compatibility) are never relaxed. Rule IDs: `C1.1` …
in the core, `§1.1` … in project rules.

## Workspace (local-only, outside the repos)

Tickets, specs, API test logs and caches can live outside the repos, in a workspace folder you choose during
`setup-project` (nothing is assumed). A typical layout, with the workspace next to the repos:

```
<parent folder>/
├── <workspace>/        tickets/<KEY>/ · API_test/<repo>/ · cache/<repo>/   (name/place chosen in setup-project)
├── repo-a/  (.dev-flow.json: "workspace": "../<workspace>")
└── repo-b/  (same workspace → one ticket folder even when a ticket spans repos)
```

## Configuration — what goes where

| File | Contains | Commit? |
|---|---|---|
| `<project>/.dev-flow.json` | Jira URL, Bitbucket workspace, workspace and folders, rules and docs paths, log file names, languages, build/test commands, local testing mode, review base branch | personal by default (`.git/info/exclude`); commit only if the whole team adopts the plugin |
| coding rules (`paths.rules` + files it lists) | the project's coding rules, e.g. `.claude/rules/rule.md` | ✅ yes, inside the repo |
| `~/.dev-flow/credentials.json` | Atlassian email + Jira/Bitbucket API tokens | ❌ never |
| `<workspace>/API_test/<repo>/config_swagger.json` | base URLs per env, bearer tokens, OAuth client, test users | ❌ never |
| `~/.dev-flow/timekeeper.json` | Timekeeper/SRM URLs, your user id, codes, ticket sources (no tokens) | ❌ personal |

Templates for all of them are in `templates/`. Run `/tai-dev-flow:setup-project` in each project and it will create them with you.

Credentials can also come from environment variables: `DEVFLOW_ATLASSIAN_EMAIL`, `DEVFLOW_JIRA_API_TOKEN`, `DEVFLOW_BITBUCKET_API_TOKEN`, and per-environment bearer tokens `DEVFLOW_TOKEN_<ENV>` (e.g. `DEVFLOW_TOKEN_DEV`).

`config_swagger.json` accepts both the new format (`environments.<env>.baseUrl`) and the older flat format (`baseUrl`, `baseUrl_dev`, `bearerToken`, …).

## Bearer tokens for API tests

`api-test` resolves a token in this order:

1. existing token in `config_swagger.json` (expired JWTs are detected before calling)
2. **browser login (default)**: the agent opens the project's UI (`login.url`) in its browser (Claude app: built-in browser; VS Code / Antigravity: Playwright MCP), **you log in yourself**, the token is read from the page and saved with `scripts/save-token.ps1`
3. `scripts/get-token.ps1`: only for identity servers that allow password / client_credentials grants (`auth.tokenUrl` set)
4. no browser tool: you capture it in DevTools and paste it into the config file

Where each project keeps its token (localStorage / sessionStorage / Authorization header) is detected at the first login and stored in `config_swagger.json` (`login.tokenFrom`, `login.tokenKey`).

Tokens are never printed, logged or sent to the chat.

## Scripts

| Script | Purpose |
|---|---|
| `scripts/fetch-ticket.ps1 <KEY> [-OutDir dir]` | Jira issue → Markdown |
| `scripts/fetch-pr.ps1 <repo> <prId> [workspace]` | Bitbucket PR metadata, diff, comments |
| `scripts/logwork-jira.ps1 <KEY> <time> [comment] [started]` | Jira worklog |
| `scripts/call-api.ps1 -Target dev -Method GET -Path /x -Expect 200` | API call with token from config, token masked |
| `scripts/stage-timer.ps1 show -Ticket KEY` | Timing table per stage (recorded automatically by hooks) |
| `scripts/tracking.ps1 status/on/off` | Turn automatic timing / feedback log on or off (personal or `-Project`) |
| `scripts/plugin-log.ps1 add/ticket-summary/summary` | Plugin feedback log in `~/.dev-flow/plugin-log.jsonl`: per-ticket summaries (automatic at `logged`), notes from `retro` or that you ask Claude to add |
| `scripts/show-config.ps1 <file>` | Print a personal config with every secret masked |
| `scripts/save-token.ps1 -Target dev -Token <v>` | Save a token captured from the browser login into the config (prints expiry only) |
| `scripts/get-token.ps1 -Target dev` | Optional: OAuth2 password/client_credentials token → config (not printed) |
| `scripts/fetch-month-tickets.ps1 -Period 2026-09 -OutFile f.json` | Tickets per source in timekeeper.json via Jira REST (JQL) |
| `scripts/plan-timekeeper.ps1 -InputFile in.json -OutDir dir` | Monthly plan: holidays, leave, meetings, even split across active tickets; CSV + post chunks |

## Troubleshooting

| Symptom | What to do |
|---|---|
| "the plugin is installed incompletely" | The installed copy lacks `reference/`, `rules/`, `templates/` or `scripts/`. Reinstall the plugin. |
| "`.dev-flow.json` is missing" | Run `/tai-dev-flow:setup-project` in that repo. |
| Hooks do nothing, or report a `pwsh` error | Install PowerShell 7, check `pwsh -v`, restart Claude Code. |
| "Blocked by tai-dev-flow: git commit …" | Expected: run the command `commit-draft` gave you yourself. |
| Credentials error when fetching a ticket | Fill `~/.dev-flow/credentials.json` (or the `DEVFLOW_*` variables); `setup-project` checks it. |
| `call-api.ps1` exit 4 `TOKEN_EXPIRED`, or a 401 | Log in again; `api-test` opens the login page and saves the new token. |
| The agent did something the rules forbid | Run `/tai-dev-flow:retro <KEY>` and record it, so the plugin can be fixed. |

## Feedback

Run `/tai-dev-flow:retro <KEY>` after a ticket: it lists what to improve in the plugin, the rules and the project
setup, and records what you accept in `~/.dev-flow/plugin-log.jsonl`. `scripts/plugin-log.ps1 summary` shows the
totals per skill. Share findings with the plugin maintainer, or open an issue or pull request on GitHub.

## Repository layout

```
.claude-plugin/          plugin.json, marketplace.json
hooks/                   hooks.json (guard + tracking hooks)
skills/<name>/           SKILL.md for each step (+ references/ for skill-specific rules and snippets)
rules/core/              core coding rules (baseline for every project)
reference/               core.md (read by every skill) + workspace.md, testing.md, tracking.md (read on demand)
scripts/                 PowerShell scripts (+ lib/, hooks/)
templates/               project/personal config templates and document templates
```

## Versioning

Every release bumps `version` in `.claude-plugin/plugin.json` and `marketplace.json`, so installs pick up the update,
and adds an entry to [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE): free to use, change and share, as long as the copyright notice stays with the code.
