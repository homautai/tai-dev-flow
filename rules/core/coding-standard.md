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

## C11.3 `var` for Local Variables
Use `var` for every local declared with an initializer. A local declared without one uses its explicit type.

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
At the top of the class: static members, then instance properties, then private fields; the constructor follows.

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
