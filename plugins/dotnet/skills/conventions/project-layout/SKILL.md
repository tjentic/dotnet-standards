---
name: project-layout
description: Use when laying out a .NET repository or service, or deciding which architecture-specific layout convention applies.
---

# .NET project layout

Owns the repository and module layout, visibility, and where dependencies are wired. The detail lives in the convention for the selected architecture.

## Agreed

- Lay out a repository and its services as the selected architecture says: `project-layout-single-service` for a single-service repository, and `project-layout-modules` for a modular service or a layered shared library. Each architecture-specific convention applies only when that architecture is selected. Why: a layout rule only makes sense for the architecture it was written for. Source: Tommy's decision, TJ Agents [`dotnet:structure`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/structure/SKILL.md).

## Check

For a layout change, check which architecture the project selects and that the matching convention was applied: [single service](../project-layout-single-service/SKILL.md) or [modules](../project-layout-modules/SKILL.md).
