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
// ❌ private readonly Dictionary<string, string> _fieldMappings = new() { ... };
// ✅ private static readonly Dictionary<string, string> _fieldMappings = new() { ... };
```

## C3.5 Materialise a Lazy IEnumerable Before Multiple Uses
A lazy `IEnumerable<T>` runs its work again on every enumeration (CA1851): LINQ queries, `yield` iterators, EF Core
after `AsEnumerable()`, Dapper with `buffered: false`. Materialise it once with `.ToList()` before using it twice.
Dapper's default `Query`/`QueryAsync` is already buffered: use `.AsList()` to get the list without copying it.

```csharp
// ❌ WRONG — the filter runs twice
var active = orders.Where(o => o.IsActive);
if (!active.Any()) return;
var ids = active.Select(o => o.Id).ToList();

// ✅ CORRECT
var active = orders.Where(o => o.IsActive).ToList();
if (active.Count == 0) return;
var ids = active.Select(o => o.Id).ToList();
```

## C3.6 Paged Lists
List and search endpoints whose result can grow are paged (page/limit or equivalent) and return the project's paged
envelope. Never return an unbounded result set.

## C3.7 Reuse HttpClient
Never create an `HttpClient` per call (`new HttpClient()` in a method or a `using` block): it exhausts sockets and
ignores DNS changes. Use `IHttpClientFactory` with typed or named clients, or one long-lived client whose
`SocketsHttpHandler.PooledConnectionLifetime` is set.

```csharp
// ✅ registration
builder.Services.AddHttpClient<IPricingClient, PricingClient>((services, client) =>
{
    var options = services.GetRequiredService<IOptions<PricingOptions>>().Value;   // C9.4
    client.BaseAddress = new Uri(options.BaseUrl);
});
```

## C3.8 Read-Only EF Core Queries
Queries whose entities are not updated use `AsNoTracking()`, or project with `Select` into a DTO, so EF Core does not
set up change tracking.

```csharp
var orders = await _dbContext.Orders
    .AsNoTracking()
    .Where(o => o.TenantId == tenantId)
    .ToListAsync(cancellationToken);
```
