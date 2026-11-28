---
description: Core file and code style — newline at EOF, usings, names, magic values, blank lines (C8)
globs: "**/*.cs"
---

## C8.1 Newline at End of File
Every source file ends with a newline character (`insert_final_newline = true` in `.editorconfig`).

## C8.2 Unused Usings
Remove unused `using` directives, especially in new DTO and model files.

## C8.3 Specific Names, Correct Plurals
- Class names are specific (`PriorityChannel`, not `Channel`) and match what the class does now; rename a class
  that has outgrown its name.
- Plurals are spelled correctly: `Entity → Entities`, `Category → Categories`, never `Entitys`.

## C8.4 Comment Magic Values
A literal with a non-obvious meaning (`AddDays(1)`, `Task.Delay(500)`) gets a comment, or better a named constant
or a configuration value.

## C8.5 No Consecutive Blank Lines
At most one blank line between blocks. Two or more in a row (especially before a closing brace) are removed.
