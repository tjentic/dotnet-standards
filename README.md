# .NET standards

Conventions for writing and reviewing .NET code, ported from TJ Agents' `dotnet` and `aspire` repositories and rewritten to the current standards. A project selects the plugins it uses, and any coding agent can read them.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    Agent([Coding agent]):::outside
    Market[[tjentic marketplace]]:::outside
    TJA[(TJ Agents repositories, private)]:::outside
    subgraph Repo[dotnet-standards]
        Dotnet[dotnet plugin]:::inside
        Efcore[efcore plugin]:::inside
        Asp[aspnetcore plugin]:::inside
        Aspire[aspire plugin]:::inside
        Check[plugin check in CI]:::inside
    end

    Agent -->|1 installs a plugin from| Market
    Market -->|2 pins a commit of| Repo
    Agent -->|3 reads skills from| Dotnet
    Efcore -->|depends on| Dotnet
    Asp -->|depends on| Dotnet
    Aspire -->|depends on| Dotnet
    TJA -->|rules ported from| Repo
    Check -->|verifies layout and frontmatter of| Repo

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

To start, select `dotnet` in a project with the plugin list from the tjentic marketplace, then open a session and invoke a skill such as `dotnet:naming`. The marketplace entries for these plugins are added separately.

Each rule is written as [`template:writing`](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says. The rules were ported from the TJ Agents `dotnet` repository at [`8aadd89`](https://github.com/tj-agents/dotnet/tree/8aadd894a6cfe3820a1582b3abc58cc7356ae189) (private) and `aspire` at [`17fbb2e`](https://github.com/tj-agents/aspire/tree/17fbb2ed7d6324bf0a57c3e08c824bc44cd8e045).

## Plugins

| Plugin | For | Skills |
| --- | --- | --- |
| `dotnet` | Any C# and .NET code | 37 conventions and 4 tasks |
| `efcore` | Projects that use EF Core, alongside `dotnet` | 6 conventions |
| `aspnetcore` | ASP.NET Core HTTP APIs, alongside `dotnet` | 2 conventions |
| `aspire` | Projects that use .NET Aspire, alongside `dotnet` | 1 task |

A convention is a rule set, and a task is a procedure that needs judgement. A skill that names a library or architecture (Reunion, Dunet, FluentValidation, xUnit, Aspire, modules) applies only to projects that use it.

## `dotnet` conventions

| Subject | Skills |
| --- | --- |
| Style and naming | `code-style`, `naming`, `fields`, `comments`, `code-excerpts`, `dtos`, `mapping` |
| Layout | `project-layout`, `project-layout-single-service`, `project-layout-modules` |
| Domain | `domain-ddd`, `domain-values`, `domain-events` |
| Errors | `error-handling`, `error-handling-carriers`, `error-handling-results`, `error-handling-terminals` |
| Data and boundaries | `repositories`, `unit-of-work`, `validation`, `messaging`, `microservice-boundaries`, `proto` |
| Composition | `dependency-injection`, `dependency-selection`, `keyed-strategies`, `keyed-unions`, `logging`, `parallelism` |
| Seeding | `seeding-scope`, `seeding-state` |
| Testing | `testing`, `testing-unit`, `testing-integration`, `testing-e2e` |
| Build | `toolchain` |
| Design | `design-checklist` |

The tasks are `debug-integration`, `debug-e2e-api`, `debug-e2e-ui` and `debug-e2e`.

## Other plugins

- `efcore`: `persistence`, `query-building`, `specification`, `concurrency`, `multitenancy` and `event-dispatch`.
- `aspnetcore`: `http-api`, which holds the `Request` and `Response` naming, and `authorization`.
- `aspire`: the `debug` task inspects a running Aspire application through its CLI or MCP tools.

## Not yet ported

- `domain-design`, the one core convention missing: TJ Agents' `domain/design` skill held no rules, only routing.
- `libraries-selected`: the library choices for a full application stack, and its "deliberately not used" list, until a project selects them.
- The project scaffold, which should become a generator in `src/`.
- A script that reconciles an end-to-end suite's checked-in baseline of passing and failing scenarios.
- The learning material, which belongs in a concept map.

## Working on this repository

Read [AGENTS.md](AGENTS.md). CI runs the plugin check from [plugin-template](https://github.com/tjentic/plugin-template), which verifies the layout, both manifests and every skill's frontmatter.
