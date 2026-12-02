---
name: design-checklist
description: Use when writing or reviewing the design of a .NET change, to check that it decides the architecture, layers, domain types, boundaries, errors, dependencies and tests before any code.
---

# .NET design checklist

Owns what a design for .NET code must decide. `design:levels` says which work needs a design, and `design:approach` says what every design contains and how much of this list a design at each level answers. Answer each decision below in the design, never in the requirements, or say why it doesn't apply. Each item lists decisions that the convention linked beside it makes, and adds no rule of its own. Several conventions apply only when the project selects their library or architecture, and the item says so. The checklist has no TJ Agents source, because TJ Agents had none for .NET.

Why: a design comes before code (Tommy, 2026-11-30), and these are the decisions the conventions here require a design to settle. The source gives no other reason.

## Agreed

### Structure

- **Architecture.** Say whether the change is in a single-service repository or a modular service, and which projects it adds or changes. Give each project's layer and what it references, with arrows pointing inward. Source: [single service](../project-layout-single-service/SKILL.md); [modules](../project-layout-modules/SKILL.md).
- **Visibility.** Say which types are `public` (contracts only) and which stay `internal`, and which assemblies need `InternalsVisibleTo`. Source: [modules](../project-layout-modules/SKILL.md).
- **Wiring.** Name each composition root, the interfaces it registers, and the lifetime of each registration. Say where a keyed lookup, if any, lives. Source: [dependency injection](../dependency-injection/SKILL.md); [keyed strategies](../keyed-strategies/SKILL.md).
- **Names.** Name each new type for its subject and role, and say which pattern word (`Factory`, `Provider`, `Resolver`, and the others) each type earns. Source: [naming](../naming/SKILL.md); [data shapes](../dtos/SKILL.md); [mappers](../mapping/SKILL.md).

### Domain

- **Values.** For each value with an invariant, give its representation (a `sealed record` unless the struct conditions hold), its factory, and any `Try` method. Source: [domain values](../domain-values/SKILL.md).
- **Entities and aggregates.** Where the project uses domain-driven design, name each aggregate root, the children it owns, and the other aggregates it references by id. Put every change that can break an invariant on the root. Source: [domain-driven design](../domain-ddd/SKILL.md).
- **Domain services.** For each business operation with no natural entity or value owner, name the domain service and say what the application service still coordinates. Source: [domain-driven design](../domain-ddd/SKILL.md).
- **Events.** List the state changes that something else reacts to, the domain event for each, and the pre-commit handler that translates it into an integration event. Say which events leave the process. Source: [domain events](../domain-events/SKILL.md); [messaging](../messaging/SKILL.md).
- **Variation by key.** For behaviour that varies by a closed key, say whether the variants share one signature (a keyed strategy) or differ (a keyed union), and how registration proves every key is covered. Source: [keyed strategies](../keyed-strategies/SKILL.md); [keyed unions](../keyed-unions/SKILL.md).

### Boundaries

- **Persistence.** If the change stores data, name each repository with its query and write methods, what each returns, which use case owns each commit, and the unit of work. Where the project selects EF Core, name the transaction shape, the migration that applies, and any lock or concurrency token (see the `efcore` plugin). Source: [repositories](../repositories/SKILL.md); [unit of work](../unit-of-work/SKILL.md).
- **Services and protocols.** For each call between services, name the consumer and the protocol the decision table gives, and for a data service say it takes no runtime dependency on another. Say how a standalone host gets the data it would otherwise receive by event. Source: [service boundaries](../microservice-boundaries/SKILL.md); [seeding scope](../seeding-scope/SKILL.md).
- **HTTP contracts.** For each endpoint, say whether it returns the DTO or a `Response`, give its `Request` record, its route and any `RouteSegment`, and its rate-limit policy if it is exposed on the trust or cost axis. Source: `aspnetcore:http-api`.
- **gRPC.** If the change adds a `.proto`, give its messages, the mappers each side owns, the error codes that cross the wire, and the credentials. Source: [gRPC and Protobuf](../proto/SKILL.md).
- **Access.** List each new permission with its `resource.action` name, the role that holds it, and the object-level check for each identified resource. Say which endpoints are anonymous. Source: `aspnetcore:authorization`.

### Errors and validation

- **Outcomes.** For each fallible operation, say which failures are expected outcomes the caller branches on and which are exceptions. Where the project selects Reunion, give the return type from the carrier table, and the error union with the cases the operation can produce. Source: [error handling](../error-handling/SKILL.md); [carriers](../error-handling-carriers/SKILL.md); [error unions](../error-handling-results/SKILL.md).
- **Terminals.** Where the project selects Reunion, for each HTTP, worker or RPC boundary that ends a Result, name the terminal method it uses, and say which dependency faults map to the explicit unavailable and timeout exceptions. Say that cancellation propagates. Source: [terminals](../error-handling-terminals/SKILL.md).
- **Validation.** For each input, say whether it is shape validation or domain eligibility, and how it is invoked: auto-validated, injected, or a domain validator. Source: [validation](../validation/SKILL.md).
- **Logging and concurrency.** List the `[LoggerMessage]` entries the change adds, and any per-item concurrent work with its bound and the reason for it. Source: [logging](../logging/SKILL.md); [parallelism](../parallelism/SKILL.md).

### Dependencies

- **Libraries.** For each job that needs a library, name the one chosen, and say which existing library, if any, does that job today. Source: [dependency selection](../dependency-selection/SKILL.md).

### Tests

- **Tests.** List the acceptance cases as things to observe, and for each the tier: unit only for substantial deterministic logic, integration for services, handlers, controllers and repositories, and end-to-end for browser behaviour. Say which cases need the real database, how each scenario fast-forwards its setup, and how seed data is built. Source: [testing](../testing/SKILL.md); [unit](../testing-unit/SKILL.md); [integration](../testing-integration/SKILL.md); [end-to-end](../testing-e2e/SKILL.md); [seeding state](../seeding-state/SKILL.md).

An example design records its answers like this. The names are made up.

```text
Architecture: single service; Domain, Application, Infrastructure, Web; references point inward.
Types:        Quantity sealed record (positive, factory Create); Order aggregate root, children by value; Customer by id.
Events:       OrderCancelledDomainEvent -> pre-commit handler -> OrderCancelledEvent through the outbox.
Persistence:  IOrderRepository.GetByIdAsync -> Order?; CancelAsync commits once through the unit of work.
HTTP:         PUT api/order/{orderId} takes OrderRequest, returns OrderDto; no rate limit (not trust or cost).
Outcomes:     CancelAsync -> UnitResult<CancelOrderError> { OrderNotFound, AlreadyShipped }; terminal: 404 and 409.
Tests:        cancelling a shipped order is refused (integration, real database); Quantity.Create rejects zero (unit).
```

## Check

For a .NET design, check that each decision above is answered or marked not applicable, and that each answer follows the convention linked beside it.
