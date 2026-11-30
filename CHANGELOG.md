# Changelog

Every release bumps `version` in `.claude-plugin/plugin.json` and `marketplace.json`. Update with
`claude plugin update tai-dev-flow@tai-dev-flow`, then restart Claude Code.

## 0.8.1 — 2026-11-30
- README: quick start, principles, who starts each skill, requirements, update, troubleshooting, feedback.
- Templates and examples no longer contain company hostnames or client ticket keys.
- Add this changelog and an MIT license.

## 0.8.0 — 2026-11-30
- Guard hook blocks `git commit` and `git push`, and asks before `dotnet ef database update|drop`,
  `Update-Database`, `Drop-Database`, `sqlcmd` and `Invoke-Sqlcmd`.
- New `retro` skill: proposes improvements to the plugin, rules and setup, and records the accepted ones.
- `paths.docs`: `ticket-clarify` reads the project's docs before asking; `ticket-spec` names the docs pages to update.

## 0.7.0 — 2026-11-30
- `ticket-clarify` asks numbered rounds of questions with a recommended answer; small change mode is round 1.
- `code-review` reports Rules and Spec in separate sections, marks Violation vs Judgement, skips tool-enforced rules.
- `ticket-spec` investigates bugs with a reproducible loop and ranked hypotheses (`references/diagnosing-bugs.md`).
- `implement` starts a bug fix with a test that fails on the bug and runs the full suite before finishing.
- Every skill ends with a "Done when" criterion.

## 0.6.3 — 2026-11-28
- `core.md`: table from the current stage to the next skill; `<tickets dir>` and `<cache dir>` defined once.
- Narrower triggers for `implement` and `ticket-fetch`; `work-log` uses the user's time zone; `setup-project` asks
  for languages.
- Shorter skill files with fewer duplicated instructions.

## 0.6.2 — 2026-11-28
- Core rules: `var` only when the type is obvious, member order per StyleCop SA1201, `_camelCase` for static fields.

## 0.6.1 — 2026-11-28
- Core rules aligned with current Microsoft .NET guidance: keywords for types, plural `[Flags]` enums, `required`,
  structured log templates, `TimeProvider`, OWASP CSV escaping, EF Core execution strategies.
- New core rules: cancellation tokens, exception handling, `HttpClient` reuse, `AsNoTracking`, options pattern,
  fallback authorization policy.

## 0.6.0 — 2026-11-28
- Core coding rules ship with the plugin (`rules/core/`, C1–C11, [Must] vs Default); project rules add to them.
- `implement` and `code-review` stop when a configured project rules file is missing; `setup-project` warns when
  rules live outside the repo.
- Team usage section in the README; all text in English, language settings default to English.

## 0.5.2 — 2026-11-28
- Fixes between skills: plugin-root check, small change mode approves the spec, commit after `api-test local`,
  decided review findings let the stage advance, skipped stages for tickets without endpoints.
- `templates/ticket.md`, `git.baseBranch`, cleanup of test data on shared environments, commit types and breaking
  changes.
- Timekeeper: posting stops at the first error, the smoke test checks the date, SRM results are filtered in the page.

## 0.5.1 and earlier
See the git history.
