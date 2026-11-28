---
description: Core performance — N+1, parallel calls, delays, static fields, IEnumerable, paging (C3)
globs: "**/*.cs"
---

## C3.1 Avoid N+1 and O(n²)
- Never call the database or an external service inside a loop. Load in one query, then map in memory.
- Compute aggregates (sums, totals) in a single pass. Do not iterate the same collection once per column.

## C3.2 Parallel Independent Calls
Independent awaits against different sources (separate services, external APIs) run in parallel with
`Task.WhenAll`, not one after another.

```csharp
// ❌ WRONG — sequential, latency adds up
var branches = await _branchService.GetBranchesAsync(...);
var products = await _productService.GetProductsAsync(...);

// ✅ CORRECT
var branchTask = _branchService.GetBranchesAsync(...);
var productTask = _productService.GetProductsAsync(...);
await Task.WhenAll(branchTask, productTask);
var branches = await branchTask;
var products = await productTask;
```
Do **not** parallelise calls that share one `DbContext`: EF Core does not support concurrent operations on the
same context instance.

## C3.3 Configurable Delays
A hard-coded `Task.Delay(1000)` scales poorly. Read the value from configuration and comment why the delay exists
(rate limit, downstream SLA, …).

```csharp
var delayMs = _configuration.GetValue("Export:RetryDelayMs", 1000);
await Task.Delay(delayMs); // give the downstream endpoint time to recover
```

## C3.4 Static vs Instance Fields
Dictionaries and lists initialised with constant values are `private static readonly`, not instance fields.

```csharp
// ❌ private readonly Dictionary<string, string> FieldMappings = new() { ... };
// ✅ private static readonly Dictionary<string, string> FieldMappings = new() { ... };
```

## C3.5 Materialise IEnumerable Before Multiple Uses
Dapper's `QueryAsync` returns `IEnumerable<T>`. Calling `.Count()` and then `.Select()` enumerates it twice. Call
`.ToList()` right after receiving the result.

```csharp
// ❌ WRONG — enumerated twice
var data = await db.QueryAsync<OrderRow>(...);
if (data.Count() == 0) throw ...;

// ✅ CORRECT
var data = (await db.QueryAsync<OrderRow>(...)).ToList();
if (!data.Any()) throw ...;
```

## C3.6 Paged Lists
List and search endpoints whose result can grow are paged (page/limit or equivalent) and return the project's paged
envelope. Never return an unbounded result set.
