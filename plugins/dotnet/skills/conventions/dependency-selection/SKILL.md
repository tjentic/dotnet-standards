---
name: dependency-selection
description: Use when adding or replacing a .NET dependency, or choosing between a package and a platform facility.
---

# .NET dependency selection

Owns when to take a dependency in a .NET project. Which libraries a full application stack chooses for each job is not here.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:libraries`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/libraries/SKILL.md) and [`dotnet:libraries-selected`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/libraries/selected/SKILL.md).

## Agreed

- Use one library per job. A second library for a job an existing one already does is the violation, even when the newcomer is better in isolation. Replace the incumbent, or don't add the newcomer. Why: two answers to one question make a solution unlearnable, and the migration that was meant to follow never finishes.
- When a dependency looks necessary despite an incumbent, answer in the pull request why the incumbent can't do the job, not in the project file. The source gives no reason for placing the answer there.
- Prefer the platform to a package. `Microsoft.Extensions.*` and the base class library have absorbed most of what a library used to be needed for. Why: each package not taken is one fewer thing to keep current across every service.
- Use `TimeProvider` for the clock, never `DateTime.Now`, and never a hand-rolled `IClock` outside the one case in `project-layout-modules`. It is testable out of the box with `Microsoft.Extensions.TimeProvider.Testing`. The source gives no further reason.
- Use `System.Text.Json` for serialization. Why: it is the framework's serializer and what ASP.NET Core already uses, and a second serializer in one process means two sets of naming and null rules.
- Use `IHttpClientFactory` for the lifetime of outbound HTTP, never a `new HttpClient()` held in a field. The source gives no reason.
- Bind configuration with `IOptions<T>`, never read it by key at a call site. The source gives no reason.

```text
Existing library already does the job -> replace it, or do not add a second library.
```

## Check

For a new package reference, name the job it does and the existing package or platform facility, if any, that already does it.
