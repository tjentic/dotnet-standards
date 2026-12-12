---
name: dependency-selection
description: Use when adding or replacing a NuGet package or other .NET dependency, choosing between a package and a platform facility, or reviewing a change that adds one.
---

# .NET dependency selection

Owns when to take a dependency in a .NET project.

- Use one library per job: replace the incumbent or keep it, even when a newcomer is better in isolation. When a second one seems necessary, say in the pull request why the incumbent can't do the job.
- Use the platform (`Microsoft.Extensions.*`, the base class library) before a package.
- Use `TimeProvider` for the clock, with `Microsoft.Extensions.TimeProvider.Testing` in tests; a hand-rolled `IClock` appears only in the one case in `project-layout-modules`.
- Use `System.Text.Json` for serialization.
- Make outbound HTTP through `IHttpClientFactory`, obtaining the client per use.
- Read configuration through `IOptions<T>` binding, not by key at a call site.

## Check

For a new package reference, name the job it does and the existing package or platform facility, if any, that already does it.
