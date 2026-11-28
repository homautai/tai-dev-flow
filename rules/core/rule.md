# Core coding rules (tai-dev-flow)

The baseline every project gets from the plugin, whoever uses it and whatever repo they work in.
`implement` and `code-review` read this index and **every file it lists, in full**, then the project's own rules
(`paths.rules` in `.dev-flow.json`).

## How core and project rules combine
- **Core first, project on top.** Project rules add to the core and adapt it to their codebase.
- **Default rules** (every rule not marked **[Must]**) may be overridden by a project rule that says something
  different about the same topic. The project rule wins. Mention the override in `implementation-notes.md` or
  `review.md` the first time it matters.
- **[Must] rules are never relaxed by a project.** If a project rule contradicts one, follow the core rule and tell
  the user about the conflict.
- **No project rules** (`paths.rules` empty): the core rules alone apply.
- **Changed code only.** The rules apply to code the ticket adds or changes. Problems in untouched code are listed
  as suggestions, not fixed (no drive-by refactors).
- **Baseline:** Microsoft's C# coding conventions and .NET design guidelines (checked November 2026, .NET 10 LTS /
  .NET 11), where the team has not chosen otherwise.
- **Scope:** written for .NET / C# backends. For another stack, apply the language-neutral rules (security,
  correctness, performance, architecture, API conventions) and let the project's rules define the rest.
- **IDs** are `C<section>.<n>`. Sections follow the usual project numbering (C2 = correctness = project §2), so a
  finding can cite "core C2.2" or "project §2.2" without confusion.

| File | Covers |
|---|---|
| [security.md](security.md) | C1 — **[Must]** authorization on every endpoint, tenant isolation, SQL injection, CSV injection, no secrets in code or logs; secure-by-default fallback policy |
| [correctness.md](correctness.md) | C2 — null handling (`required`, no `!`), error signalling, async consistency (no blocking, no `async void`), unused parameters, input validation, CSV consistency, explicit fallbacks, server-resolved values, cancellation tokens, exception handling |
| [performance.md](performance.md) | C3 — N+1 and O(n²), parallel independent calls, configurable delays, static fields, lazy `IEnumerable`, paged lists, `HttpClient` reuse, `AsNoTracking` |
| [code-quality.md](code-quality.md) | C4 — UTC time and `TimeProvider`, structured logging (constant templates), access modifiers, partial classes, streams, dead code, extension method consistency |
| [database.md](database.md) | C5 — EF Core connection lifecycle, complete migrations, naming, `Microsoft.Data.SqlClient`, **[Must]** database changes are user-run, transactions and execution strategies |
| [grpc.md](grpc.md) | C6 — only for repos with `.proto` files: field population, **[Must]** backward compatibility |
| [architecture.md](architecture.md) | C7 — single responsibility, no duplicate endpoints, consistent error handling, one source of truth, constants matching the DB |
| [style.md](style.md) | C8 — newline at EOF, unused usings, specific names and correct plurals, commented magic values, no double blank lines |
| [configuration.md](configuration.md) | C9 — config keys exist in appsettings, boolean flags, no commented-out production code, options pattern for new settings |
| [naming.md](naming.md) | C10 — naming by identifier type (incl. type parameters, primary constructors), `Async` suffix and action names, boolean prefixes, no underscore on public members, no Hungarian notation, enum names (plural for `[Flags]`), names differing only in case |
| [coding-standard.md](coding-standard.md) | C11 — class nouns, language keywords for types, `var` only when the type is obvious, Allman braces, member order (StyleCop SA1201), blank lines, no abbreviations, method length, API URLs and HTTP verbs, `PUT` implies `GET /{id}` |
| [api-documentation.md](../../skills/api-doc/references/api-documentation.md) | C12 — the FE API comment, used by the `api-doc` skill (project override: `paths.apiDocRules`) |

When writing or reviewing code, treat this list as the checklist. Do not skip a file because its name sounds
unrelated to the task.
