---
description: Core naming — identifiers, Async suffix, boolean prefixes, public members, Hungarian notation, enums (C10)
globs: "**/*.cs"
---

## C10.1 Naming by Identifier Type

| Identifier | Rule | Example |
|---|---|---|
| Class | PascalCase | `ClientActivity` |
| Interface | PascalCase with `I` prefix | `IShape` |
| Method | PascalCase | `ClearStatistics()` |
| Property | PascalCase | `public string Name { get; set; }` |
| Private field, static included | `_camelCase` (team choice; Microsoft's docs use `s_` for static fields) | `private string _name;` `private static readonly TimeSpan _timeout;` |
| Local variable, parameter | camelCase | `int itemCount` |
| Constant | PascalCase | `public const string ShippingType = "..."` |
| Enum | PascalCase; singular, plural for `[Flags]` (C10.6) | `public enum Direction { North, East }` |
| Type parameter | `T`, or descriptive with `T` prefix | `TEntity`, `TKey` |
| Primary constructor parameter | camelCase in a class/struct, PascalCase in a record | `class OrderService(IOrderRepository orderRepository)` |
| Local function | PascalCase | `static int CountItems() => ...` |
| Attribute class | ends with `Attribute` | `AuditableAttribute` |

## C10.2 Async Suffix
Every `async` method ends with `Async`.

```csharp
// ❌ public async Task<string> GetData() { ... }
// ✅ public async Task<string> GetDataAsync() { ... }
```
ASP.NET Core trims `Async` from controller action names by default (`SuppressAsyncSuffixInActionNames = true`).
When an action is referenced by name (`CreatedAtAction(nameof(GetByIdAsync), …)`, `Url.Action`), give it
`[ActionName("GetById")]` or use the trimmed name, otherwise the route is not found.

## C10.3 Boolean Prefix
Boolean names start with `Is`, `Has`, `Can`, `Should`, `Was` or `Any`.

```csharp
// ❌ bool saved; bool active;
// ✅ bool isSaved; bool isActive; bool hasPermission; bool canDelete;
```

## C10.4 No Underscore on Public Members
The `_` prefix is for private fields only.

```csharp
// ❌ public ScopedContext _scopedContext { get; set; }
// ✅ public ScopedContext ScopedContext { get; set; }
```

## C10.5 No Hungarian Notation

```csharp
// ❌ int iCounter; string strName; bool bIsActive;
// ✅ int counter; string name; bool isActive;
```

## C10.6 Enum Names
- A non-flags enum has a singular name; a `[Flags]` enum has a plural name.
- No `Enum`, `Flag` or `Flags` suffix, and no prefix on the values.

```csharp
// ❌ public enum CoinEnum { ... }       [Flags] public enum PermissionFlags { ... }
// ✅ public enum Coin { ... }           [Flags] public enum Permissions { None = 0, Read = 1, Write = 2 }
```

## C10.7 No Names That Differ Only in Case
Two parameters or locals in the same scope never differ only by letter case (`name` and `Name`).
