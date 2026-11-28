---
description: Core coding standard — class nouns, aliases, var, braces, member order, blank lines, method length, API URLs and verbs (C11)
globs: "**/*.cs"
---

## C11.1 Class Names Are Nouns
```csharp
// ❌ public class ProcessData { }
// ✅ public class DataProcessor { }
```

## C11.2 Language Keywords for Types
Use the language keywords (`string`, `int`, `bool`) instead of the runtime type names (`String`, `Int32`, `Boolean`)
everywhere, including static member access: `int.Parse`, `string.Join`, `string.IsNullOrEmpty` (IDE0049 default).

## C11.3 `var` Only When the Type Is Obvious
Follows Microsoft's C# coding conventions:
- Use `var` when the type is obvious from the right side: `new`, an explicit cast, a literal.
- Use the explicit type when it is not, e.g. the result of a method call.
- `for` loop variables use `var`; `foreach` loop variables use the explicit element type.
- LINQ query results use `var` (they are often anonymous or deeply generic types).
- Do not rely on the variable name to show the type.

```csharp
var orders = new List<Order>();                  // ✅ obvious from new
var total = (decimal)row["Total"];               // ✅ explicit cast
OrderSummary summary = _service.Summarise(id);   // ✅ not obvious from the call
var summary = _service.Summarise(id);            // ❌
foreach (Order order in orders) { ... }          // ✅ explicit element type
```

## C11.4 Allman Braces
Opening brace on its own line, aligned with the closing brace.

```csharp
// ❌ if (condition) { DoSomething(); }
// ✅ if (condition)
//    {
//        DoSomething();
//    }
```

## C11.5 Member Order
Follow StyleCop SA1201: fields, constructors, finalizer, delegates, events, enums, interfaces, properties, indexers,
methods, nested types. Within a group: constants before fields, static before instance, public before private
(SA1202–SA1204).

```csharp
public class OrderService
{
    private const int MaxRetries = 3;
    private static readonly TimeSpan _timeout = TimeSpan.FromSeconds(30);
    private readonly IOrderRepository _orderRepository;

    public OrderService(IOrderRepository orderRepository)
    {
        _orderRepository = orderRepository;
    }

    public int PendingCount { get; private set; }

    public async Task<Order> GetAsync(int id, CancellationToken cancellationToken) { ... }

    private void Validate(Order order) { ... }
}
```

## C11.6 One Blank Line Between Members
Exactly one blank line between consecutive members (methods, properties, fields): never none, never two or more.

## C11.7 No Blank Line Between Attribute and Target
```csharp
// ❌ [HttpGet]
//
//    public IActionResult Get() { }
// ✅ [HttpGet]
//    public IActionResult Get() { }
```

## C11.8 No Abbreviations
Write names out in full. Accepted: `Id`, `Dto`, `Uri`, `Xml`, `Ftp`, plus any the project lists.

## C11.9 Methods of 20 Lines or Fewer
A method longer than 20 lines is split into private helpers. Exceptions: switch statements and declarative
configuration blocks.

## C11.10 API URLs
Kebab-case plural nouns, no verbs.

```
❌ /campaignManager   /create-campaign-manager
✅ /campaign-managers  /campaign-managers/{id}
```

## C11.11 HTTP Verbs
`GET` list / by id · `POST` create · `PUT /{id}` full update · `PATCH /{id}` partial update · `DELETE /{id}`.
A project may define exceptions (e.g. `POST …/search` for complex search requests); its rule then applies.

## C11.12 `PUT /{id}` Implies `GET /{id}`
A feature with an Edit endpoint (`PUT /{id}`) also has a Detail endpoint (`GET /{id}`) from the start, so the FE can
prefill the edit form. The Detail response reuses the field names of the `PUT` body where practical, plus the
read-only display fields the screen needs. This applies only when there is a `PUT`; it does not mean every feature
needs all four verbs.
