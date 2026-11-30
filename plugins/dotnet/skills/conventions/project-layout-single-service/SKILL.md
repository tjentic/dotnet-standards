---
name: project-layout-single-service
description: "Use when laying out a single-service .NET repository: its projects, optional hosts, test projects and project reference direction."
---

# Single-service structure

Owns the single-service repository layout, the optional host projects and the project reference direction. It applies only to the single-service architecture.

## Agreed

### Layout

Project layout depends on the selected options. Conditional entries appear only when the option is selected.

```text
<Name>/
  <Name>.slnx
  global.json
  Directory.Build.props
  Directory.Packages.props
  .editorconfig
  .gitattributes
  .gitignore
  AGENTS.md
  CLAUDE.md
  .github/workflows/ci.yml
  src/
    <Name>.Domain/
      <Name>.Domain.csproj
    <Name>.Application/
      <Name>.Application.csproj
    <Name>.Infrastructure/                 when data is selected
      <Name>.Infrastructure.csproj
      ServiceCollectionExtensions.cs
      Persistence/ApplicationDbContext.cs  EF Core only
    <Name>.Web/                            when web is selected
      <Name>.Web.csproj
      Program.cs
      appsettings.json
    <Name>.Functions/                      when functions is selected
      <Name>.Functions.csproj
      Program.cs
      host.json
      local.settings.json
    <Name>.Worker/                         when worker is selected
      <Name>.Worker.csproj
      Program.cs
      appsettings.json
  tests/
    <Name>.UnitTests/                      when unit tests are selected
      <Name>.UnitTests.csproj
    <Name>.IntegrationTests/               when integration tests are selected
      <Name>.IntegrationTests.csproj
    <Name>.IntegrationTests.Fixtures/      when integration tests are selected
      <Name>.IntegrationTests.Fixtures.csproj
      ApiFixture.cs
```

- Put production projects in `src` and test projects in `tests`. Root files pin tooling (`global.json`), centralize package versions (`Directory.Packages.props`), configure formatting (`.editorconfig`) and provide CI. The paired instruction files describe the selected architecture. Source: Tommy's decision, TJ Agents [`dotnet:structure-single-service`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/structure/single-service/SKILL.md).

### Projects and references

- `Domain` holds entities, value objects and domain events, and references nothing. `Application` holds services, repository interfaces, DTOs and requests, and mappers, and references `Domain`; its services follow the application-service role in `project-layout-modules`. `Infrastructure` references `Application` and `Domain` and supplies the selected persistence. Why: dependencies then point inward, so the domain stays free of infrastructure. Source: Tommy's decision, as above.
- Selected `Web`, `Functions` and `Worker` projects are process entry points and composition roots, and each references `Application` and `Infrastructure` when selected. Durable Functions is an extension in `Functions`, not a separate process or project. Put integration fixture infrastructure in its own project. Source: Tommy's decision, as above.

### Host naming

- "Api" is a module's endpoint layer (`X.Api` in `project-layout-modules`), and "Web" is the process host that serves the whole web API. Why: the two words name different things, so using one for both misleads. Source: Tommy's decision, as above.

```text
<Name>.Web/              the process host: serves the whole web API
  <Name>.Web.csproj
<Module>.Api/             a module's endpoint layer (project-layout-modules)
  <Module>.Api.csproj
```

## Check

For a new project or reference, check that it sits in `src` or `tests`, that `Domain` references nothing, and that references point inward.
