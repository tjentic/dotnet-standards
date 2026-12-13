---
name: project-layout-modules
description: "Use when laying out, changing or reviewing a modular .NET service or a layered shared library: layers, visibility, project names, module facades and cross-module rules."
---

# Module structure

Owns module and library layering, visibility, project naming and the cross-module rules.

Applies only to a modular service or layered shared library. A module is a unit of audience-facing functionality; a shared library, not tied to one module's data, has the same layering and is consumed by several modules or services.

## Layers

| Layer | Holds | Add it for | Visibility |
|---|---|---|---|
| `X.Contracts` | Interfaces, events, marker and value types other consumers see | A cross-boundary surface: a cross-module facade, cross-service events, public types | `public` |
| `X.Domain` | Entities, value objects, domain events, with no infrastructure dependencies | Any of those | `internal` |
| `X.Application` | Service and repository interfaces, validators, internal DTOs, mappers | Abstractions distinct from their implementations | `internal` |
| `X.Infrastructure` | EF configurations, `DbContext`, implementations, event handlers, DI registration | Implementations or EF mappings | `internal` |
| `X.Api` | Controllers and HTTP-specific extensions | HTTP endpoints; modules only | `internal` |

```text
Contracts       → Kernel (and other Contracts when sharing base types)
Domain          → Contracts, Kernel
Application     → Domain, Contracts, Kernel
Infrastructure  → Application, Domain, Contracts, Kernel, framework deps
Api             → Application, Contracts, Kernel, ASP.NET
```

- Add only the layers the component needs, and point references only inward.
- An application service orchestrates one use case: `OrderService.PlaceAsync` returns the operation value or completion, with the use case's expected failures.
- Resolve `TimeProvider` in `Application` or `Infrastructure` once per operation and pass the instant into domain methods; an EF-materialized entity can't hold a clock. Declare an `IClock` in `Domain` only when a domain service consumes it, implemented in `Infrastructure` over `TimeProvider`.

## Visibility

- Make `*.Domain` entities `internal`, promoted to `public` only where another module needs the type, such as a cross-module read-projection target. Give `InternalsVisibleTo` to the module's own Infrastructure and Api assemblies and, on the owning project, its unit and integration test assemblies.
- Keep `*.Api` controllers `internal` with a custom `ControllerFeatureProvider` overriding `IsController`; the default discovers only public types, so without it the routes silently don't exist. Make a controller `public` only where something outside the assembly resolves the type.

## Project naming

Prefix a module's projects with its service segment; leave genuinely cross-service shared libraries unprefixed, with the same per-layer folders minus the `<Service>` segment and `Api`.

```text
<Service>/Modules/<Module>/
  <Product>.<Service>.<Module>.Contracts/
  <Product>.<Service>.<Module>.Domain/
  <Product>.<Service>.<Module>.Application/
  <Product>.<Service>.<Module>.Infrastructure/
  <Product>.<Service>.<Module>.Api/
  Tests/
    <Product>.<Service>.<Module>.UnitTests/
    <Product>.<Service>.<Module>.IntegrationTests/
```

## Cross-module rules

- Each module reads only from its own `DbContext`, per stance too: a tenant-independent read context composes only that module's model configuration. Add no service-wide context over every module's model; even integration fixtures read back through the owning module's context.
- Communicate across modules through an `IXModule` facade in `Contracts` for commands and narrow queries, or an integration event for fan-out.
- A module locks only its own rows. The owner enforces its invariant through a role interface it calls that other modules implement over their own data, or through an event. A facade exposes a use case, never a lock.
- Hold cross-module foreign keys as plain primitives (`int WarehouseId`, `Guid UserId`) with no navigation property. Put shared reference vocabulary in an enum in the shared contracts package, not a shared table or reference `DbContext`.

## Module facades

An `IXModule` implementation is an adapter: it depends on the owning module's application service or a focused use-case interface and forwards its `Option` or `Result` directly, with no repository, mapper, `DbContext`, mapping, validation or result reconstruction of its own. Add the operation to the cohesive `IXService`, or a focused query or command service if that has grown too broad. Implement different cross-module semantics as an application use case the facade adapts.

## Check

Check that references point inward, visibility follows the cascade, no module queries another's `DbContext`, and a facade only forwards.
