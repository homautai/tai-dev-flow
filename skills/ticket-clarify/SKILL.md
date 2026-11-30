---
name: ticket-clarify
description: Interview the user about a fetched ticket in numbered rounds of questions until every decision needed for the spec is made — business rules, API contract, validation, auth/tenant, DB, edge cases, FE impact — recording decisions (D#) and open questions (OQ#) in questions.md. Use after ticket-fetch, when the user says "ask me", "grill", "clarify", or when a ticket is too vague to spec.
argument-hint: "<JIRA-KEY>"
---

# Ticket clarify (grill)

Read `../../reference/core.md` first (path relative to this file; stop if it is missing: the plugin is installed incompletely). Inputs: `<tickets dir>/<KEY>/ticket.md` and any existing `questions.md`.

## Facts are yours, decisions are the user's
Look up how the code works instead of asking about it; ask the user only for decisions. Keep the lookups small,
because questions come first and code reading only sharpens them:
- **Project docs first:** if `paths.docs` is set, search it for the feature's terms and business rules (up to 3
  reads, outside the code budget). A question the docs already answer is not asked.
- **Budget: at most 6 tool calls on the codebase** (code searches and source-file reads) before the first round.
  Count them. Reading the plugin's own files and this ticket's folder does not count. When the budget is used up,
  ask the round you have.
- Spend them on entry points: the endpoint or controller, the main handler or service, the entity or table, and
  any earlier ticket folder in the same area. Read only the relevant part of each file.
- Between rounds: at most 2 targeted lookups to check a specific answer.
- Stay at the level of questions. Following call chains, reading stored procedures or infrastructure, and looking
  for a root cause belong to the investigation step of `ticket-spec` (with the user's OK); work in this context,
  without sub-agents. When you catch yourself asking "why does it fail" or "where is it called from", turn it into
  a question or an `OQ` and move on.

Write what you found in `questions.md` under "Answered by reading the code or docs", citing `file:line`.

## Round 1: small change?
Judge the size from `ticket.md`. If it looks small (one script, one bug in one place, no API or contract change),
make the first round a single question: use **small change mode** (`dev-flow`, Small change mode) with your
recommendation. Every other question depends on that answer. Otherwise start with the next section.

## Rounds
Some decisions only make sense once another is settled. Work in rounds:
1. Ask every question whose prerequisites are already settled, numbered **Q1, Q2, …**, each with a bold title.
   A question that depends on an unanswered one waits for a later round.
2. Each question says why it matters (what changes in the code depending on the answer) and gives the options,
   with your recommendation marked ➡️ and its reason. Word it so that "yes" accepts the recommendation.
3. Keep a round to what the user can answer in one reply, about 3–7 questions, starting with those that unblock
   the most others.
4. After each reply, write each answer to `questions.md` straight away as `D#` (decided) or `OQ#` (open, with who
   can answer it: BA / FE / PO). Use `<plugin-root>/templates/questions.md` the first time. An answer that
   contradicts the ticket or an earlier decision goes back into the next round.
5. Work out the next round from what is now settled.

## Coverage checklist (skip items that clearly do not apply)
1. Goal and users: which screen or flow, and who uses it
2. Acceptance criteria: each one testable? Anything implied but not written?
3. API contract: new or changed endpoints, URL and verb conventions from the rules, request/response
   shape, status codes, paging/sorting/filtering
4. Validation and error messages
5. Authorization, policies, multi-tenant isolation
6. Data: tables, columns, migrations, seed data, stored procedures, backfill of existing rows
7. Edge cases: empty, null, duplicates, concurrency, large data, time zones
8. Backward compatibility: breaking changes for FE or other consumers
9. Out of scope: what will **not** be done
10. Testing: which environments, test data needed, anything only a human can verify

## Finish
Stop when no question is left to ask (every checklist item is decided, recorded as an `OQ`, or clearly not
relevant, and nothing is silently assumed) or when the user says it is enough. Summarise the decisions (D#) and
the blocking open questions (OQ#), update `state.json` to `clarified`, and suggest `ticket-spec`. Blocking OQs do
not stop the spec; they are carried into it as risks.

**Done when:** `questions.md` holds every answer as D#/OQ#, the summary is shown, and `stage` is `clarified`.
