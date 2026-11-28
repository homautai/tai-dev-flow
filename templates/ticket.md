<!-- Layout of ticket.md, the same as scripts/fetch-ticket.ps1 writes. Use it when the ticket comes from a Jira MCP
     tool instead of the script. Drop this comment, keep the order, and leave out Sub-tasks / Linked Issues /
     Comments when they are empty. Convert Jira rich text (ADF) to Markdown: keep lists, tables, code and links. -->
# [{{KEY}}] {{summary}}

- **Status**: {{status name, or N/A}}
- **Priority**: {{priority name, or N/A}}
- **Assignee**: {{display name, or Unassigned}}
- **Reporter**: {{display name, or N/A}}
- **Created**: {{created, as Jira returns it}}
- **Jira Link**: {{jira.baseUrl}}/browse/{{KEY}}

## Description

{{description as Markdown, or *No description provided.*}}

### Sub-tasks

- **{{SUBTASK-KEY}}**: {{summary}} [{{status}}]

### Linked Issues

- {{relation, e.g. is blocked by}} **{{LINKED-KEY}}**: {{summary}} [{{status}}] ({{link type name}})

### Comments

#### Comment by {{author}} on {{created}}
{{comment body as Markdown}}

