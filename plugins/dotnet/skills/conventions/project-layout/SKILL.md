---
name: project-layout
description: Use when laying out a .NET repository or service, naming its projects, or deciding which architecture-specific layout convention applies.
---

# .NET project layout

Owns which layout convention applies to a repository, and the project names every layout shares. The layouts themselves are `project-layout-single-service` for a single-service repository, and `project-layout-modules` for a modular service or a layered shared library.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:structure`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/structure/SKILL.md), [`dotnet:structure-modules`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/structure/modules/SKILL.md) and [`dotnet:structure-single-service`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/structure/single-service/SKILL.md).

## Agreed

- Lay out a repository and its services as the selected architecture says. Each architecture-specific convention applies only when that architecture is selected. The source gives no reason.
- Call a module's endpoint layer `Api` and the process host that serves the whole web API `Web`. Both architecture conventions state this rule, so it lives here once. The source gives no reason.

```text
<Name>.Web/              the process host: serves the whole web API
  <Name>.Web.csproj
<Module>.Api/            a module's endpoint layer (project-layout-modules)
  <Module>.Api.csproj
```

## Check

For a layout change, check which architecture the project selects and that its convention was applied: [single service](../project-layout-single-service/SKILL.md) or [modules](../project-layout-modules/SKILL.md). Check that no project calls an endpoint layer `Web` or a process host `Api`.
