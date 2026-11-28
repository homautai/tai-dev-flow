---
description: Core code quality — UTC time, logging, access modifiers, partial classes, streams, dead code (C4)
globs: "**/*.cs"
---

## C4.1 Time in UTC
Use `DateTime.UtcNow` (or `DateTimeOffset.UtcNow`), never `DateTime.Now`. Store and compare in UTC; convert to the
user's or tenant's local time only for display and export file names.
New code whose logic depends on the current time takes a `TimeProvider` (.NET 8+) and calls `GetUtcNow()`, so tests
can control time (`FakeTimeProvider`). Register `TimeProvider.System` in DI.

## C4.2 Logging
- Use the injected `ILogger` (`_logger`), not a static logger (`Log.`).
- The message template is a constant with named placeholders. Never build it with `$"..."` or `+` (CA2254):
  that breaks structured logging and search.
- Pass the exception as the **first** argument of `LogError` / `LogWarning`, not inside the message.
- The log prefix names the method it is in. Copy-pasted prefixes make logs misleading.
- Message templates have balanced braces and parentheses and log the right id.

```csharp
// ❌ Log.Error(ex.Message, ex.StackTrace);
// ✅ _logger.LogError(ex, "[ExportOrdersAsync] Unhandled exception: {Message}", ex.Message);

// ❌ _logger.LogInformation("Start (OrderId: {OrderId}", id);   // missing )
// ✅ _logger.LogInformation("Start (OrderId: {OrderId})", id);

// ❌ _logger.LogInformation($"Order {orderId} created");          // interpolated template
// ✅ _logger.LogInformation("Order {OrderId} created", orderId);
```
On hot paths, prefer source-generated `[LoggerMessage]` methods: no boxing or allocations, and the compiler checks
the template.

## C4.3 Access Modifiers
Methods used only inside the class are `private`. Do not expose internal helpers as `public` without a reason.

## C4.4 Partial Classes and Interfaces
A new file of a partial class declares just `public partial class Foo`, without repeating the base class and
interface list. The interface of a partial class is itself a `partial interface`.

## C4.5 Stream Management
When a method returns a `MemoryStream` it wrote to, create the `StreamWriter` with `leaveOpen: true` so disposing
the writer does not close the stream.

```csharp
using var writer = new StreamWriter(stream, Encoding.UTF8, 1024, leaveOpen: true);
// ... write, then writer.Flush()
stream.Position = 0;
return stream;
```

## C4.6 Dead Code and Dead Dependencies
- Remove unreachable code and redundant null checks.
- Remove constructor parameters that are injected but never used by the class or any subclass.
- Remove unused `using static` imports: they suggest a dependency that does not exist.

## C4.7 Extension Method Consistency
Extension methods in the same group share the same signature pattern. If one accepts a configurable separator, all do.
