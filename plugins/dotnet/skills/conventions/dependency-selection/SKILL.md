---
name: dependency-selection
description: Use when adding or replacing a .NET dependency, or choosing between a package and a platform facility.
---

# .NET dependency selection

Owns when to take a dependency in a .NET project.

- Use one library per job. Replace the incumbent or don't add the newcomer, even when the newcomer is better in isolation.
- When a dependency looks necessary despite an incumbent, say in the pull request why the incumbent can't do the job.
- Prefer the platform (`Microsoft.Extensions.*`, the base class library) to a package.
- Use `TimeProvider` for the clock (`Microsoft.Extensions.TimeProvider.Testing` in tests), never `DateTime.Now`; a hand-rolled `IClock` appears only in the one case in `project-layout-modules`.
- Use `System.Text.Json` for serialization.
- Use `IHttpClientFactory` for outbound HTTP, with the client obtained per use from the factory, never a `new HttpClient()` held in a field.
- Bind configuration with `IOptions<T>` never read by key at a call site.

```text
Existing library already does the job -> replace it, or do not add a second library.
```

## Check

For a new package reference, name the job it does and the existing package or platform facility, if any, that already does it.
