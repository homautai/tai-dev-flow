---
description: Core configuration — appsettings keys, boolean flags, commented-out code (C9)
globs: "**/*.cs, **/appsettings*.json"
---

## C9.1 Config Keys Exist in appsettings
Every new `_configuration.GetValue<T>("Key")` has a matching entry in `appsettings.json`, even when the code has a
safe default. Invisible keys cause silent misconfiguration.

## C9.2 Boolean Flags Without `== true`
`GetValue<bool>(key)` already returns `false` when the key is missing. Never compare a `bool` with `== true`
(for a `bool?`, `== true` is correct).

```csharp
// ❌ if (isCountryFilterEnabled == true) { ... }
// ✅ if (isCountryFilterEnabled) { ... }
```

## C9.3 No Commented-Out Production Code
Do not merge code commented out "until testing is done". Merge it when it is ready, behind a feature flag if needed,
or track it in a ticket.

## C9.4 Options Pattern for New Settings
A new group of related settings binds to an options class, validated at startup, and is injected as `IOptions<T>`
(`IOptionsSnapshot<T>` / `IOptionsMonitor<T>` when values change at runtime). Do not scatter `GetValue("...")`
calls for it. Existing single keys may stay as they are (C9.1 still applies).

```csharp
builder.Services.AddOptions<PricingOptions>()
    .Bind(builder.Configuration.GetSection(PricingOptions.SectionName))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```
