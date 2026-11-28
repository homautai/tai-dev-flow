---
description: Core correctness — null safety, error signalling, async, validation, fallbacks (C2)
globs: "**/*.cs"
---

## C2.1 Null Handling
- Null-check results from repository queries, external service calls (HTTP, gRPC) and JSON deserialization.
- **Never use the null-forgiving operator `!`** to silence a nullable warning. Add an explicit guard.
- Non-nullable properties set by a framework use `required` (C# 11+). `= null!` is accepted only for EF Core
  navigation properties, where constructor binding is not possible.
- These rules assume nullable reference types are on (`<Nullable>enable</Nullable>`). Where a project has them off,
  null-check the same results anyway.
- Wrap JSON deserialization in `try/catch (JsonException)` when processing many items: one bad row must not stop
  the whole run.

```csharp
// ❌ WRONG — crashes when the lookup misses
var statusId = (await _lookupService.GetValuesAsync(typeName))!.First().Id;

// ✅ CORRECT
var values = await _lookupService.GetValuesAsync(typeName);
if (values is null || values.Count == 0)
{
    _logger.LogWarning("[ResolveStatusAsync] No values for type {TypeName}", typeName);
    return null;   // method returns int?: "not found" is a normal outcome here (C2.2)
}
var statusId = values.First().Id;
```

## C2.2 Return Types and Error Signalling
- Never return a magic value to signal failure (`Id = 0`, `-1`, an empty string). Throw a descriptive exception.
- `null` is allowed only when the return type is nullable (`T?`) and "not found" is a normal outcome the caller
  must handle. Never return `null` for an actual error.
- A `Task<bool>` that only ever returns `true` or throws becomes `Task`.

## C2.3 Async Consistency
- Use the async variant throughout (`OpenAsync`, `CommitAsync`, `RollbackAsync`, `CloseAsync`). Do not mix sync and
  async calls for the same kind of operation in one service.
- Never block on async code with `.Result`, `.Wait()` or `.GetAwaiter().GetResult()`.
- No `async void`, except event handlers: exceptions from it cannot be caught and crash the process.

## C2.4 Method Parameters Must Be Used
Every parameter a method receives is used. This matters most for ids and filters passed on to a query or stored
procedure: a silently ignored filter is a latent bug.

```csharp
// ❌ WRONG — branchIds received but never passed to the stored procedure
new { Page = page, Limit = limit }

// ✅ CORRECT
new { Page = page, Limit = limit, BranchIds = string.Join(",", branchIds) }
```

## C2.5 Input Validation
- Validate and allow-list enum and status values before persisting. Never save `request.Status` as received.
- Validate type or mode parameters that drive routing at the controller level: a null or misspelled value must not
  fall through to a default branch.

## C2.6 CSV Export Consistency
Header count and value count always match. Apply the same column filter to headers and values.

## C2.7 No Silent Implicit Fallbacks
A chain or `switch` that dispatches by type handles the default case explicitly: throw for invalid input, or
comment why the fallback is intended. Never let execution fall through to an ambiguous return.

## C2.8 Values Travelling With an Id or Code Are Resolved Server-Side
When a request carries an id or code **plus** another value that belongs to it (a name, a description), and that
value is persisted, the server resolves it from the real source. It never stores the client's copy.
1. Preferred: do not store it; look it up by the id on every read.
2. If it must be a stored column: look the code up and store that value.

```csharp
// ❌ WRONG — a stale or wrong name from the client silently corrupts stored data
order.ProductName = command.ProductName;

// ✅ CORRECT — resolve from the source using only the code
var product = await _productService.GetByCodeAsync(command.ProductCode)
    ?? throw new InvalidDataException($"Invalid product code: {command.ProductCode}");
order.ProductName = product.Name;
```
If the field is already part of a shipped request contract, keep accepting it (and ignore it) unless the user
explicitly asks to change the contract.

## C2.9 Cancellation
- Async methods that do I/O accept a `CancellationToken cancellationToken` as their last parameter and pass it to
  every call that accepts one (CA2016): EF Core, Dapper `CommandDefinition`, `HttpClient`, other services.
- Controller actions take a `CancellationToken cancellationToken` parameter; ASP.NET Core cancels it when the
  client disconnects.
- Pass `CancellationToken.None` explicitly only for work that must finish anyway (e.g. writing an audit record).

## C2.10 Exception Handling
- Catch only exceptions you can handle. Never catch `Exception` and swallow it: log and rethrow, or let the global
  exception handler deal with it.
- Rethrow with `throw;`, never `throw ex;`, which loses the stack trace (CA2200).
- To add context, wrap: `throw new InvalidOperationException("Import of file X failed", ex);`.
- For cancellation, catch `OperationCanceledException` (the base of `TaskCanceledException`).

```csharp
// ❌ WRONG — swallows the error and resets the stack trace
catch (Exception ex) { _logger.LogError(ex.Message); }
catch (SqlException ex) { throw ex; }

// ✅ CORRECT
catch (SqlException ex) when (ex.Number == 2627)
{
    throw new DuplicateOrderException(command.OrderNumber, ex);
}
```
