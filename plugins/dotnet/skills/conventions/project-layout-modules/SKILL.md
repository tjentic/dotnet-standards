---
name: project-layout-modules
description: "Use when laying out a modular .NET service or a layered shared library: layers, visibility, project naming, module facades and cross-module rules."
---

# Module structure

Owns module and library layering, visibility, project naming and the cross-module rules.

Applies only to a modular service or layered shared-library architecture. It covers **modules** (a unit of audience-facing functionality) and **shared libraries** not tied to one module's data; the layering is the same, except that several modules or services consume a shared library.

## Layers

Pick the layers the component needs; not every module has all five.

| Layer | Purpose | Visibility |
|---|---|---|
| `X.Contracts` | Cross-boundary surface: interfaces, events, marker types and value types other consumers see | `public` |
| `X.Domain` | Entities, value objects, domain events. Pure types with no infrastructure dependencies | `internal` |
| `X.Application` | Service and repository interfaces, validators, internal DTOs, mappers | `internal` |
| `X.Infrastructure` | EF configurations, `DbContext`, concrete implementations, event handlers, DI registration | `internal` |
| `X.Api` | Controllers and HTTP-specific extensions. Modules only: a shared library exposes no HTTP | `internal` |

```text
Contracts       → Kernel (and other Contracts when sharing base types)
Domain          → Contracts, Kernel
Application     → Domain, Contracts, Kernel
Infrastructure  → Application, Domain, Contracts, Kernel, framework deps
Api             → Application, Contracts, Kernel, ASP.NET
```

- Point arrows only inward: `Domain` never references `Infrastructure`, and `Contracts` never references `Application`.
- Add a layer only when the component needs it: `Contracts` for a cross-boundary surface (a cross-module facade, cross-service events, public types; a purely internal helper has none); `Domain` for entities, value objects or domain events; `Application` when abstractions are distinct from their infrastructure implementations; `Infrastructure` for concrete implementations behind those abstractions or EF mappings; `Api` for HTTP endpoints.
- An application service in `Application` orchestrates one use case: `OrderService.PlaceAsync` returns the operation value or completion, with the use case's expected failures.

## Time

Resolve `TimeProvider` in `Application` or `Infrastructure`, once per operation, and pass the instant into domain methods as a value. An entity holds no clock, because EF materializes it and can't inject one. Declare an `IClock` in `Domain` only when a domain service consumes it, implemented in `Infrastructure` over `TimeProvider`.

## Visibility cascade

- `*.Contracts` types are `public`. `*.Domain` entities are `internal` by default, promoted to `public` only where another module legitimately needs the type, such as a cross-module read-projection target. `*.Application` interfaces and `*.Infrastructure` implementations are `internal`, with `InternalsVisibleTo` for the module's own Infrastructure and Api assemblies. Declare `InternalsVisibleTo` for the unit and integration test assemblies on the owning project.
- `*.Api` controllers are `internal` too. ASP.NET's default `ControllerFeatureProvider.IsController` requires a public type, so this needs a custom provider overriding `IsController`; without one the routes silently don't exist. Make a controller `public` only where something outside the assembly resolves the type.

## Project naming

A module's project names include the owning service segment, and genuinely cross-service shared libraries are unprefixed. A shared library takes the same per-layer folders without the `<Service>` segment and without an `Api` project.

```text
<Service>/Modules/<Module>/
  <Product>.<Service>.<Module>.Contracts/
  <Product>.<Service>.<Module>.Domain/
  <Product>.<Service>.<Module>.Application/
  <Product>.<Service>.<Module>.Infrastructure/
  <Product>.<Service>.<Module>.Api/  a module's endpoint layer
  Tests/
    <Product>.<Service>.<Module>.UnitTests/
    <Product>.<Service>.<Module>.IntegrationTests/
```

## Cross-module rules

- Run zero cross-module runtime queries: every module reads only from its own `DbContext`, per stance too. Where a module has both a tenant-bound context and a tenant-independent read context, the read context still composes only that module's own model configuration. Add no service-wide context over every module's model, not even for integration fixtures; each fixture reads back through the owning module's own context.
- Cross-module communication is a facade or an event: an `IXModule` facade in `Contracts` for commands and narrow queries, or an integration event for fan-out.
- A module locks only its own rows. The owner enforces its own invariant, through a role interface it calls that the other modules implement over their own data, or through an event; a facade exposes a use case, never a lock.
- Cross-module foreign keys are plain primitives (`int WarehouseId`, `Guid UserId`), with no navigation property across a boundary. Shared reference vocabulary is an enum in the shared contracts package, not a table every module keys into, and there is no shared reference `DbContext`.

## A module facade adapts a use case

An `IXModule` implementation is a cross-module adapter. It depends on the owning module's application service or a focused use-case interface and forwards the declared `Option` or `Result` directly. It injects no repository, mapper or `DbContext`, and duplicates no mapping, validation or typed-result reconstruction. Add the operation to the cohesive `IXService` where it belongs, or introduce a focused query or command service if that interface has grown too broad. Where the cross-module contract needs different semantics, implement them as an application use case and keep the facade as its adapter.

## Check

Check that references point inward, visibility follows the cascade, no module queries another's `DbContext`, and a facade only forwards.
