---
name: design-checklist
description: Use when writing or reviewing the design of a .NET change, to check that it decides the architecture, layers, domain types, boundaries, errors, dependencies and tests before any code.
---

# .NET design checklist

Owns what a design for .NET code must decide. The `dev:design` convention says which work needs a design and what every design contains, and `dev:write-design` applies this list. Answer each decision below in the design, or say why it doesn't apply. Each answer follows the .NET convention linked beside it, so this list adds no rules of its own. Several conventions apply only when the project selects their library or architecture, and the item says so.

Why: these decisions are costly to change once code exists, and a design that leaves them open is reviewed against them later, at higher cost. Source: [TJentic plan, design before code](https://github.com/tjentic/tjentic/blob/c2f9be2068cc75fd391bb37cea39e891c21beec3/plans/migration/PLAN.md#design-before-code-in-every-project) (Tommy, 2026-11-30); the conventions linked below.

## Agreed

### Structure

- **Architecture.** Say whether the change is in a single-service repository or a modular service, and which projects it adds or changes. Give each project's layer and what it references, with arrows pointing inward. Why: the layout rules differ by architecture, and references are hard to reverse. Source: [single service](../project-layout-single-service/SKILL.md); [modules](../project-layout-modules/SKILL.md).
- **Visibility.** Say which types are `public` (contracts only) and which stay `internal`, and which assemblies need `InternalsVisibleTo`. Why: `public` should then mean the cross-boundary contract. Source: [modules](../project-layout-modules/SKILL.md).
- **Wiring.** Name each composition root, the interfaces it registers, and the lifetime of each registration. Say where a keyed lookup, if any, lives. Why: a lifetime longer than a dependency's is a captive dependency. Source: [dependency injection](../dependency-injection/SKILL.md); [keyed strategies](../keyed-strategies/SKILL.md).
- **Names.** Name each new type for its subject and role, and say which pattern word (`Factory`, `Provider`, `Resolver`, and the others) each type earns. Why: each word then means one thing across the codebase. Source: [naming](../naming/SKILL.md); [data shapes](../dtos/SKILL.md); [mappers](../mapping/SKILL.md).

### Domain

- **Values.** For each value with an invariant, give its representation (a `sealed record` unless the struct conditions hold), its factory, and any `Try` method. Why: construction then lives on the type. Source: [domain values](../domain-values/SKILL.md).
- **Entities and aggregates.** Where the project uses domain-driven design, name each aggregate root, the children it owns, and the other aggregates it references by id. Put every change that can break an invariant on the root. Why: only the root can enforce a rule that spans its children. Source: [domain-driven design](../domain-ddd/SKILL.md).
- **Domain services.** For each business operation with no natural entity or value owner, name the domain service and say what the application service still coordinates. Why: the entity keeps the rules for its own valid state. Source: [domain-driven design](../domain-ddd/SKILL.md).
- **Events.** List the state changes that something else reacts to, the domain event for each, and the pre-commit handler that translates it into an integration event. Say which events leave the process. Why: publishing from the write path loses messages. Source: [domain events](../domain-events/SKILL.md); [messaging](../messaging/SKILL.md).
- **Variation by key.** For behaviour that varies by a closed key, say whether the variants share one signature (a keyed strategy) or differ (a keyed union), and how registration proves every key is covered. Why: the two shapes need different rules. Source: [keyed strategies](../keyed-strategies/SKILL.md); [keyed unions](../keyed-unions/SKILL.md).

### Boundaries

- **Persistence.** If the change stores data, name each repository with its query and write methods, what each returns, which use case owns each commit, and the unit of work. Where the project selects EF Core, name the transaction shape, the migration that applies, and any lock or concurrency token (see the `efcore` plugin). Why: these are the choices that lose data when they are made late. Source: [repositories](../repositories/SKILL.md); [unit of work](../unit-of-work/SKILL.md).
- **Services and protocols.** For each call between services, name the consumer and the protocol the decision table gives, and for a data service say it takes no runtime dependency on another. Say how a standalone host gets the data it would otherwise receive by event. Why: the protocol is decided by who calls. Source: [service boundaries](../microservice-boundaries/SKILL.md); [seeding scope](../seeding-scope/SKILL.md).
- **HTTP contracts.** For each endpoint, say whether it returns the DTO or a `Response`, give its `Request` record, its route and any `RouteSegment`, and its rate-limit policy if it is exposed on the trust or cost axis. Why: services must stay callable from non-HTTP consumers. Source: [HTTP API](../http-api/SKILL.md).
- **gRPC.** If the change adds a `.proto`, give its messages, the mappers each side owns, the error codes that cross the wire, and the credentials. Why: a code the client can't map is a contract mismatch. Source: [gRPC and Protobuf](../proto/SKILL.md).
- **Access.** List each new permission with its `resource.action` name, the role that holds it, and the object-level check for each identified resource. Say which endpoints are anonymous. Why: an endpoint without a requirement is open to every signed-in user. Source: [authorization](../authorization/SKILL.md).

### Errors and validation

- **Outcomes.** For each fallible operation, give its return type from the carrier table and, where it has expected failures, its error union with the cases it can produce. Say which failures are exceptions. Why: callers see exactly what can fail. Source: [error handling](../error-handling/SKILL.md); [carriers](../error-handling-carriers/SKILL.md); [error unions](../error-handling-results/SKILL.md).
- **Terminals.** For each boundary that ends a Result, say how its cases map to a response and which dependency faults stay exceptions. Why: one mapping keeps every endpoint's errors consistent. Source: [terminals](../error-handling-terminals/SKILL.md).
- **Validation.** For each input, say whether it is shape validation or domain eligibility, and how it is invoked: auto-validated, injected, or a domain validator. Why: validating in the wrong place runs it twice or never. Source: [validation](../validation/SKILL.md).
- **Logging and concurrency.** List the `[LoggerMessage]` entries the change adds, and any per-item concurrent work with its bound and the reason for it. Why: an unbounded loop grows with the data. Source: [logging](../logging/SKILL.md); [parallelism](../parallelism/SKILL.md).

### Dependencies

- **Libraries.** For each job that needs a library, name the one chosen, and say which existing library, if any, does that job today. Why: one library per job. Source: [dependency selection](../dependency-selection/SKILL.md).

### Tests

- **Tests.** List the acceptance cases as things to observe, and for each the tier: unit only for substantial deterministic logic, integration for services, handlers, controllers and repositories, and end-to-end for browser behaviour. Say which cases need the real database, how each scenario fast-forwards its setup, and how seed data is built. Why: the design's tests are what the build is checked against, and the default tier is integration. Source: [testing](../testing/SKILL.md); [unit](../testing-unit/SKILL.md); [integration](../testing-integration/SKILL.md); [end-to-end](../testing-e2e/SKILL.md); [seeding state](../seeding-state/SKILL.md).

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
