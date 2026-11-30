---
name: dependency-selection
description: Use when adding or replacing a .NET dependency.
---

# .NET dependency selection

Owns when to take a dependency in a .NET project.

## Agreed

- Use one library per job. A second library for a job an existing one already does is the violation, even when the newcomer is better in isolation. Replace the incumbent, or don't add the newcomer. Why: two answers to one question make a solution hard to learn, and the migration that was meant to follow never finishes. Source: Tommy's decision, TJ Agents [`dotnet:libraries`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/libraries/SKILL.md) and [`dotnet:libraries-selected`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/libraries/selected/SKILL.md).
- When a dependency looks necessary despite an incumbent, answer in the pull request why the incumbent can't do the job, not in the project file. Source: Tommy's decision, [`dotnet:libraries-selected`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/libraries/selected/SKILL.md).

```text
Existing library already does the job -> replace it, or do not add a second library.
```

## Check

For a new package reference, name the job it does and the existing package, if any, that already does it.
