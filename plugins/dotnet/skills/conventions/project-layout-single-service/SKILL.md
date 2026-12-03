---
name: project-layout-single-service
description: "Use when laying out a single-service .NET repository: its projects, optional hosts, test projects and project reference direction."
---

# Single-service structure

Owns the single-service repository layout, the optional host projects and the project reference direction.

Applies only to the single-service architecture. Host naming is `project-layout`.

## Layout

Conditional entries appear only when the option is selected.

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

Production projects go in `src` and test projects in `tests`. Root files pin tooling (`global.json`), centralize package versions (`Directory.Packages.props`), configure formatting (`.editorconfig`) and provide CI. The paired instruction files describe the selected architecture.

## Projects and references

- `Domain` holds entities, value objects and domain events, and references nothing. `Application` holds services, repository interfaces, DTOs and requests, and mappers, and references `Domain`; its services follow the application-service role in `project-layout-modules`. `Infrastructure` references `Application` and `Domain` and supplies the selected persistence.
- Selected `Web`, `Functions` and `Worker` projects are process entry points and composition roots, each referencing `Application` and `Infrastructure` when selected. Durable Functions is an extension in `Functions`, not a separate process or project. Integration fixture infrastructure lives in its own project.

## Check

Check that a new project sits in `src` or `tests`, `Domain` references nothing, and references point inward.
