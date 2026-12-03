---
name: design-checklist
description: Use when writing or reviewing the design of a .NET change, to check that it decides the architecture, layers, domain types, boundaries, errors, dependencies and tests before any code.
---

# .NET design checklist

Owns what a design for .NET code must decide.

`design:levels` says which work needs a design and `design:approach` how much of this list each level answers. Answer each decision in the design, not the requirements, or say why it doesn't apply. The linked convention sets the rules; an item marked "where the project selects" applies only then.

## Structure

- **Architecture.** Single-service or modular; the projects added or changed, each one's layer and references, pointing inward. See [single service](../project-layout-single-service/SKILL.md); [modules](../project-layout-modules/SKILL.md).
- **Visibility.** Which types are `public` (contracts only) or `internal`, and which assemblies need `InternalsVisibleTo`. See [modules](../project-layout-modules/SKILL.md).
- **Wiring.** Each composition root, the interfaces it registers with their lifetimes, and where any keyed lookup lives. See [dependency injection](../dependency-injection/SKILL.md); [keyed strategies](../keyed-strategies/SKILL.md).
- **Names.** Each new type's subject and role, and the pattern word (`Factory`, `Provider`, `Resolver` and the others) it earns. See [naming](../naming/SKILL.md); [data shapes](../dtos/SKILL.md); [mappers](../mapping/SKILL.md).

## Domain

- **Values.** For each value with an invariant: its representation (a `sealed record` unless the struct conditions hold), its factory and any `Try` method. See [domain values](../domain-values/SKILL.md).
- **Entities and aggregates.** Where the project uses domain-driven design: each aggregate root, the children it owns and the aggregates it references by id, with every invariant-breaking change on the root. See [domain-driven design](../domain-ddd/SKILL.md).
- **Domain services.** Each business operation with no natural entity or value owner, its domain service, and what the application service still coordinates. See [domain-driven design](../domain-ddd/SKILL.md).
- **Events.** Each state change something reacts to, its domain event, the pre-commit handler that translates it into an integration event, and which events leave the process. See [domain events](../domain-events/SKILL.md); [messaging](../messaging/SKILL.md).
- **Variation by key.** For behaviour varying by a closed key: one shared signature (keyed strategy) or differing ones (keyed union), and how registration proves every key covered. See [keyed strategies](../keyed-strategies/SKILL.md); [keyed unions](../keyed-unions/SKILL.md).

## Boundaries

- **Persistence.** If the change stores data: each repository's query and write methods and what they return, which use case owns each commit, and the unit of work. Where the project selects EF Core, the transaction shape, the migration and any lock or concurrency token (see the `efcore` plugin). See [repositories](../repositories/SKILL.md); [unit of work](../unit-of-work/SKILL.md).
- **Services and protocols.** For each call between services, the consumer and the protocol the decision table gives; that a data service takes no runtime dependency on another; how a standalone host gets data it would otherwise receive by event. See [service boundaries](../microservice-boundaries/SKILL.md); [seeding scope](../seeding-scope/SKILL.md).
- **HTTP contracts.** For each endpoint: DTO or `Response`, its `Request` record, route and any `RouteSegment`, and its rate-limit policy if exposed on the trust or cost axis. See `aspnetcore:http-api`.
- **gRPC.** For a new `.proto`: its messages, the mappers each side owns, the error codes that cross the wire and the credentials. See [gRPC and Protobuf](../proto/SKILL.md).
- **Access.** Each new permission's `resource.action` name, the role holding it, the object-level check for each identified resource, and which endpoints are anonymous. See `aspnetcore:authorization`.

## Errors and validation

- **Outcomes.** For each fallible operation, which failures are expected outcomes the caller branches on and which are exceptions. Where the project selects Reunion, the return type from the carrier table and the error union's cases. See [error handling](../error-handling/SKILL.md); [carriers](../error-handling-carriers/SKILL.md); [error unions](../error-handling-results/SKILL.md).
- **Terminals.** Where the project selects Reunion, the terminal method each HTTP, worker or RPC boundary uses to end a Result, which dependency faults map to the explicit unavailable and timeout exceptions, and that cancellation propagates. See [terminals](../error-handling-terminals/SKILL.md).
- **Validation.** For each input, shape validation or domain eligibility, and whether it is auto-validated, injected or a domain validator. See [validation](../validation/SKILL.md).
- **Logging and concurrency.** The `[LoggerMessage]` entries added, and any per-item concurrent work with its bound and reason. See [logging](../logging/SKILL.md); [parallelism](../parallelism/SKILL.md).

## Dependencies

- **Libraries.** For each job needing a library, the one chosen and any existing library doing that job today. See [dependency selection](../dependency-selection/SKILL.md).

## Tests

- **Tests.** The acceptance cases as things to observe, each with its tier: unit only for substantial deterministic logic, integration for services, handlers, controllers and repositories, end-to-end for browser behaviour. Which cases need the real database, how each scenario fast-forwards its setup, and how seed data is built. See [testing](../testing/SKILL.md); [unit](../testing-unit/SKILL.md); [integration](../testing-integration/SKILL.md); [end-to-end](../testing-e2e/SKILL.md); [seeding state](../seeding-state/SKILL.md).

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

Check that each decision is answered or marked not applicable and follows its linked convention.
