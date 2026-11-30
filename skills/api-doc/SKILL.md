---
name: api-doc
description: Write the FE-facing API comment for a ticket into the project's API comments file, following the plugin's API documentation rules — scope, every endpoint with full URL, annotated request (enum value tables), real response, exact error conditions, Notes for FE, shared lookup endpoints — as a draft the user posts to Jira themselves. Use after api-test passes, or when the user asks for API comments / API doc for FE.
argument-hint: "<JIRA-KEY>"
---

# API doc for FE

Read first:
- `../../reference/core.md` (path relative to this file; stop if it is missing: the plugin is installed incompletely)
- **`references/api-documentation.md`**. These are the rules (§1–§6). This file only describes the steps.
  If `paths.apiDocRules` is set in `.dev-flow.json`, read that file too. Where the two differ, the project's file wins.

An API comment is a **deliverable of the ticket** (§1). A ticket that adds or changes an endpoint is not done until this is written.
A ticket that changes no endpoint skips this stage (core.md, stages that do not apply).

## Preconditions (§4)
- Every endpoint must have a logged self-test in the API test logs. If one is missing, run `api-test` and log it **before** drafting, not after.
- Field names, types, defaults and enum values come from the **current code** (request/response models, commands, validators, enums as they stand now) plus the logged test results. Never take them from the ticket's AC text or from memory.

## Steps
1. List the endpoints this ticket adds or changes, from the spec and the diff.
2. Check which shared lookup or reference-data endpoints the screen needs: dropdown sources, enum lists and similar (§2).
   - If one is already documented under its own shared heading, link to it.
   - If not, document it under its own heading. Do not tie it to this ticket's number.
3. Read the request/response models, validators, enums, handlers and the controller/route for each endpoint.
4. Write the section in **English** (§3), exactly as §2 lays it out, using `<plugin-root>/templates/api-doc-section.md`.
   Take each response from the passing test in the log; trim long arrays and anonymise real personal data.
5. Where to write (§6): append to `apiTest.apiDocFile` under `## <KEY> — <title>`.
   - If the ticket's contract was revised later, add a **dated sub-entry**. Do not rewrite history.
   - Flag a breaking change explicitly.
6. Self-check against §2 before finishing: Scope, the APIs table, and all five parts for every endpoint.

## Finish (§5)
- This is a **draft**: leave posting to the user. Call a Jira tool only if they explicitly ask for it in the same turn.
- Tell the user the section heading and file, so they can review and post it.
- Update `state.json` to `documented`, then suggest `work-log`.

**Done when:** the section is appended under `## <KEY> — <title>`, passes the §2 self-check, the user has the
heading and file, and `stage` is `documented`.
