---
name: retro
description: Look back at a ticket or session run with tai-dev-flow and propose improvements to the plugin, the coding rules and the project setup — where the agent got stuck, rules it broke that a hook or analyzer could catch, instructions that changed nothing, missing access — then record the accepted ones in the plugin feedback log. Run explicitly with /tai-dev-flow:retro [KEY].
argument-hint: "[<JIRA-KEY>]"
disable-model-invocation: true
---

# Retro

Read `../../reference/core.md` first (path relative to this file; stop if it is missing: the plugin is installed incompletely).

The goal is a better plugin for the whole team: every finding becomes a concrete change someone can make. This
skill proposes and records; it changes no skill, rule or project file itself.

## Sources
- The current conversation (or the session the user names).
- With a ticket key: its folder in `<tickets dir>` (`state.json`, `questions.md`, `spec.md`, `review.md`,
  `implementation-notes.md`), the stage times from `<plugin-root>/scripts/stage-timer.ps1 show -Ticket <KEY>`, and
  earlier feedback from `<plugin-root>/scripts/plugin-log.ps1 summary`.

## What to look for
Each finding points at what happened (a turn, a file, a review row), not at a general impression.
1. **Lost or slow:** long searches, questions the code or docs already answered, a wrong direction, a stage that
   took far longer than the others. → a pointer in a skill, project docs (`paths.docs`), or a sharper step.
2. **Rules broken:** findings in `review.md`, user corrections, guard-hook blocks. Mechanical ones (formatting,
   naming, analyzer-checkable patterns) → a hook, analyzer or `.editorconfig` entry. Judgement ones → a core or
   project rule.
3. **Instructions that changed nothing:** steps the agent skipped or that the model does anyway. → sharpen the
   wording or delete the line.
4. **Tool economy:** the same files read many times, very large outputs, repeated manual steps. → a script or a
   narrower step.
5. **Missing access:** logs, environments, test data or permissions the agent needed. → setup or `.dev-flow.json`.
6. **What worked well:** worth keeping when the plugin changes.

## Output
A table ordered by severity (High: led to a wrong result or a broken rule; Medium: cost real time; Low: polish):

| # | Severity | What happened (evidence) | Proposed change | Where (skill / core rule / project rule / repo setup) |
|---|---|---|---|---|

Ask which findings to record. Record each accepted one:
`pwsh -NoProfile -File "<plugin-root>/scripts/plugin-log.ps1" add -Ticket <KEY> -Skill <skill concerned, or other> -Type <stuck|rule-break|correction|good> -Note "<what happened> → <proposed change>"`.
Use `stuck` for 1, 4 and 5, `rule-break` for 2, `correction` for 3, `good` for 6. Keep notes to one line, without
code, customer data or secrets.

**Done when:** the table is shown, the user has chosen, and each accepted finding is in the plugin log.
