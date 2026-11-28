---
description: Core configuration — appsettings keys, boolean flags, commented-out code (C9)
globs: "**/*.cs, **/appsettings*.json"
---

## C9.1 Config Keys Exist in appsettings
Every new `_configuration.GetValue<T>("Key")` has a matching entry in `appsettings.json`, even when the code has a
safe default. Invisible keys cause silent misconfiguration.

## C9.2 Boolean Flags Without `== true`
`GetValue<bool>(key)` already returns `false` when the key is missing. Never compare a `bool` with `== true`.

```csharp
// ❌ if (isCountryFilterEnabled == true) { ... }
// ✅ if (isCountryFilterEnabled) { ... }
```

## C9.3 No Commented-Out Production Code
Do not merge code commented out "until testing is done". Merge it when it is ready, behind a feature flag if needed,
or track it in a ticket.
