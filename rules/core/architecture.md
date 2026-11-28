---
description: Core architecture — single responsibility, duplicate endpoints, error handling, one source of truth (C7)
globs: "**/*.cs"
---

## C7.1 Single Responsibility
- Do not put unrelated classes in the same file (e.g. a mapping class inside a constants file).
- A one-off helper class does not get its own interface or abstraction layer.

## C7.2 No Duplicate Endpoints
Before adding an endpoint, check whether an existing one already covers the need. Duplicates drift apart and double
the maintenance.

## C7.3 Consistent Error Handling
The same kind of error is handled the same way across the service. Do not let one method throw while a similar one
returns a magic value: pick one pattern and use it everywhere (C2.2).

## C7.4 One Source of Truth
Do not define the same list of values (statuses, types, filter options) both in a constants class and in a database
table: one of them will go stale. If the values live in the database and can be fetched, query them; a constants
class may hold the lookup *type names*, never the values.

```csharp
// ❌ WRONG — hard-codes values that are already rows in the lookup table
public static class OrderStatus { public static readonly List<LookupDto> Values = new() { new(1, "Open"), new(2, "Closed") }; }

// ✅ CORRECT — resolve by type name against the database
var statuses = await _lookupService.GetValuesAsync(LookupTypes.OrderStatus);
```

## C7.5 Constants Must Match the Database Type
If a constants class is unavoidable, its `Id` / `Code` type matches the database column type (both `int` or both
`string`), so comparisons never silently fail.
