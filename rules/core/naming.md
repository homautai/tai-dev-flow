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
| Private field | `_camelCase` | `private string _name;` |
| Local variable, parameter | camelCase | `int itemCount` |
| Constant | PascalCase | `public const string ShippingType = "..."` |
| Enum | PascalCase, singular | `public enum Direction { North, East }` |

## C10.2 Async Suffix
Every `async` method ends with `Async`.

```csharp
// ❌ public async Task<string> GetData() { ... }
// ✅ public async Task<string> GetDataAsync() { ... }
```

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

## C10.6 Enum Names Without `Enum` / `Flag` / `Flags` Suffix

```csharp
// ❌ public enum CoinEnum { ... }
// ✅ public enum Coin { ... }
```

## C10.7 No Names That Differ Only in Case
Two parameters or locals in the same scope never differ only by letter case (`name` and `Name`).
