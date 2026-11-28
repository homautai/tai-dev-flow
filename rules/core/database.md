---
description: Core database — EF Core connection lifecycle, migrations, naming, SqlClient, user-run changes, transactions (C5)
globs: "**/*Repository*.cs, **/*Context*.cs, **/Migrations/**/*.cs, **/*Service*.cs, **/*.sql"
---

## C5.1 EF Core Connection Lifecycle
**Never dispose an EF Core-managed connection** (`using var` on `_dbContext.Database.GetDbConnection()`). It is
shared with the `DbContext`; disposing it breaks every later operation in the same scope.

```csharp
// ❌ WRONG — disposes the DbContext's shared connection
using var connection = _dbContext.Database.GetDbConnection();

// ✅ CORRECT — open if needed, close (not dispose) when done
var connection = _dbContext.Database.GetDbConnection();
var wasOpen = connection.State == ConnectionState.Open;
if (!wasOpen) await connection.OpenAsync();
try { /* Dapper queries */ }
finally { if (!wasOpen) await connection.CloseAsync(); }
```
Need an independent connection? Create a new one (connection factory or a fresh `SqlConnection`) and dispose that.

## C5.2 Complete Migrations
- Declare foreign keys explicitly in the migration when a relationship exists.
- `Down()` reverses `Up()`, in reverse order.

## C5.3 Naming Consistency
Table and column names are consistent within a domain and follow the project's naming convention. Do not reuse
one table name across databases whose schemas differ.

## C5.4 Use Microsoft.Data.SqlClient
`System.Data.SqlClient` is the legacy package. Use `Microsoft.Data.SqlClient`, which EF Core also uses.

## C5.5 Database Changes Are User-Run [Must]
Creating migration files and generating SQL scripts is fine (`dotnet ef migrations add`, `dotnet ef migrations
script`). **Never apply them**: no `dotnet ef database update`, no running scripts, against any database, local
included, unless the user says so for that one change. A past OK does not carry over. Hand the migration and the
script to the user and list what must run on each environment in `implementation-notes.md`.

## C5.6 Transactions for Multi-Step Writes
Writes that must succeed or fail together run in one transaction, committed and rolled back with the async APIs
(C2.3). Do not leave half-written data when a later step fails. One `SaveChangesAsync` is already a transaction;
several of them, or EF Core mixed with Dapper on the same connection, need an explicit one.

If the context uses a retrying execution strategy (`EnableRetryOnFailure`), wrap the whole transaction in the
strategy, otherwise EF Core throws `InvalidOperationException`:

```csharp
var strategy = _dbContext.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    await using var transaction = await _dbContext.Database.BeginTransactionAsync(cancellationToken);
    // ... several SaveChangesAsync / Dapper calls ...
    await transaction.CommitAsync(cancellationToken);
});
```
