---
description: Core security — authorization, tenant isolation, SQL and CSV injection, secrets (C1)
globs: "**/*.cs"
---

All rules in this file are **[Must]**: a project may add to them, never relax them.

## C1.1 Authorization on Every Endpoint [Must]
- Every new controller action carries explicit authorization that matches the rest of its controller (policy,
  role or permission attribute). A bare `[Authorize]` in a controller whose other actions use a policy is a gap.
- An endpoint that deliberately skips authentication (`[AllowAnonymous]`, a public webhook) carries a comment saying why.
- Endpoints that create or change data are authorized unless they are an intentional public API.

## C1.2 Tenant Isolation [Must]
In a multi-tenant system every query on tenant data filters by the tenant key (e.g. `TenantId`), using the tenant
the server resolved for the caller. An entity id or a customer id is never enough on its own.

```csharp
// ❌ WRONG
_repository.Orders.FindByCondition(o => o.Id == request.OrderId)

// ✅ CORRECT
_repository.Orders.FindByCondition(o => o.Id == request.OrderId && o.TenantId == request.TenantId)
```

## C1.3 SQL Injection [Must]
- Never build SQL by concatenating or interpolating user input.
- Values go in as parameters: Dapper parameters, EF Core LINQ, or EF Core's parameterised raw SQL APIs.
- Raw SQL text (`FromSqlRaw`, `ExecuteSqlRaw`, Dapper strings) contains only constant text. Dynamic identifiers
  (table, column, sort field) come from an allow-list, never straight from the request.

## C1.4 CSV and Spreadsheet Injection [Must]
When writing CSV or Excel exports: double internal quotes, quote values that contain `,`, `"` or a line break, and
neutralise values starting with `=`, `+`, `-` or `@` (e.g. prefix `'`) so a spreadsheet does not run them as formulas.

```csharp
if (value.Contains("\"")) value = value.Replace("\"", "\"\"");
if (value.Contains(",") || value.Contains("\"") || value.Contains("\n") || value.Contains("\r"))
    value = $"\"{value}\"";
```

## C1.5 No Secrets in Code, Logs or Committed Config [Must]
Credentials for shared or production environments (connection strings with passwords, API keys, tokens, client
secrets) live in user secrets, environment variables or a vault. Never in source code, committed `appsettings*.json`,
log messages or exception messages. Never log tokens or `Authorization` headers.
