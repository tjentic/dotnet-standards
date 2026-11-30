# .NET standards

Conventions for writing and reviewing .NET code, ported from TJ Agents' `dotnet` and `aspire` repositories and rewritten to the current standards. Each rule keeps its reason and its source. A project selects the plugins it uses, and any coding agent can read them.

The sources are the TJ Agents `dotnet` repository at [`8aadd89`](https://github.com/tj-agents/dotnet/tree/8aadd894a6cfe3820a1582b3abc58cc7356ae189) (private) and `aspire` at [`17fbb2e`](https://github.com/tj-agents/aspire/tree/17fbb2ed7d6324bf0a57c3e08c824bc44cd8e045).

## Plugins

| Plugin | For | Skills |
| --- | --- | --- |
| `dotnet` | Any C# and .NET code | 40 conventions and 4 tasks |
| `efcore` | Projects that use EF Core, alongside `dotnet` | 6 conventions |
| `aspire` | Projects that use .NET Aspire, alongside `dotnet` | 1 task |

`http-api` and `authorization` are in `dotnet` for now, where TJ Agents had them. They may move to an `aspnetcore` plugin later.

A convention is a rule set, and a task is a procedure that needs judgement. A convention applies to a stack only when the project selects it: a skill that names Reunion, Dunet, FluentValidation, xUnit or Aspire applies to projects that use them. The marketplace entries for these plugins are added separately.

## `dotnet` conventions

| Subject | Skills |
| --- | --- |
| Style and naming | `code-style`, `naming`, `fields`, `comments`, `code-excerpts`, `dtos`, `mapping` |
| Layout | `project-layout`, `project-layout-single-service`, `project-layout-modules` |
| Domain | `domain-design`, `domain-ddd`, `domain-values`, `domain-events` |
| Errors | `error-handling`, `error-handling-carriers`, `error-handling-results`, `error-handling-terminals` |
| Data and boundaries | `repositories`, `unit-of-work`, `validation`, `messaging`, `microservice-boundaries`, `proto`, `http-api`, `authorization` |
| Composition | `dependency-injection`, `dependency-selection`, `keyed-strategies`, `keyed-unions`, `logging`, `parallelism` |
| Seeding | `seeding-scope`, `seeding-state` |
| Testing | `testing`, `testing-unit`, `testing-integration`, `testing-e2e` |
| Design | `design-checklist` |

The tasks are `debug-integration`, `debug-e2e-api`, `debug-e2e-ui` and `debug-e2e`.

## `efcore`

`persistence`, `query-building`, `specification`, `concurrency`, `multitenancy` and `event-dispatch`.

## `aspire`

The `debug` task inspects a running Aspire application through its CLI or MCP tools.

## Not yet ported

The following wait for a decision, so they are not here. See the pull request that added this repository for the reasons.

- `libraries-selected`, the library choices for a full application stack.
- `toolchain`, because TJ Agents' `build` skill held no rules.
- The project scaffold, which should become a generator in `src/`.
- The learning material, which belongs in a concept map.

## Working on this repository

Read [AGENTS.md](AGENTS.md). CI runs the plugin check from [plugin-template](https://github.com/tjentic/plugin-template), which verifies the layout, both manifests and every skill's frontmatter.
