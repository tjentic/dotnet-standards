---
name: seeding-scope
description: Use when writing a development or test seeder, a seeding simulator, or a fixture that needs seeded data, to decide what may be written directly.
---

# Seeding scope

Owns what a seeder may and may not write directly, the dev and test split, seeding simulators, and the sanctioned exceptions.

Applies to .NET development and test seeders whatever the persistence library. EF Core detail is `efcore:persistence`, and how seed state is built is `seeding-state`.

## A seeder writes only what production writes directly

- Write only data that production code writes directly. If production creates it as a reaction (to an event, an outbox message, a handler firing or a webhook), the seeder drives that same trigger instead of writing the row: no `context.X.Add(...)` or `AddRange(...)` against storage whose entity only a handler writes.
- Seed none of these directly: read-model projections and event-synced replicas (anything a `XChangedEvent` handler writes, including a replica named `*Entity`, since the rule follows how the row is written); user rows a handler creates in reaction to a registration event; profile or membership rows alongside those users or from an invitation-accept flow (only a founding owner membership seeds with its own aggregate); external-provider records such as payout accounts and customer records; inbox, outbox and messaging rows; anything else whose only production write sits inside an integration or domain event handler, an outbox dispatcher or a webhook handler. An empty table at seed time isn't a defect: the event hasn't been processed yet.
- Before writing a seeder body, open the entity's repository, service or handler. If the only production `.Add` or `.AddRange` on that storage sits inside an event handler, make the trigger fire.

## Dev seeder and test seeder

A dev seeder runs in development and E2E environments through the host's database initializer. A test seeder runs in integration tests only; E2E and dev startup use the dev seeder. If an E2E fixture lacks data, the fix is in a dev seeder.

## A standalone host gets the producing service's simulator

A service run standalone needs the projection data it would receive in production, or its tables stay empty, the UI shows nothing and dependent E2E scenarios fail. Use a seeding simulator: a small worker host owned by the producing service that publishes its canonical integration events on startup and exits, so the consumer's projection handlers run unchanged.

```csharp
public sealed class OrderSeedSimulator
{
    private readonly IIntegrationEventPublisher integrationEventPublisher;
    private readonly OrderSeedState seedState;

    public OrderSeedSimulator(IIntegrationEventPublisher integrationEventPublisher, OrderSeedState seedState)
    {
        this.integrationEventPublisher = integrationEventPublisher;
        this.seedState = seedState;
    }

    public Task SeedAsync(CancellationToken ct = default) =>
        integrationEventPublisher.PublishAsync(seedState.OrderCreated, ct);
}
```

- The producer owns a seed-contracts package of canonical event records, built from the seed state (see `seeding-state`), so its seeders and the simulator derive from one source. Register the simulator as a resource in the consumer's standalone host, not in an umbrella host where the real producer already runs.
- Dependency direction runs one way: a producer's seed-contracts package is referenced by its consumers and references none of them. A simulator belongs only to a data service whose peers don't run, not to an agnostic adapter service, which owns no seed catalogue and no simulator.

## Sanctioned exceptions

- An integration-test projection seeder may insert read-model rows directly. A read-model module may ship an `XProjectionTestSeeder` only when all three hold: it is driven from the same canonical seed catalogue as the dev and E2E simulator; it is a test seeder, so dev and E2E keep the simulator, event and handler path; and it maps each spec through the same `Create(...)` call, field for field, as the handler. Test code calls no `db.XReadModels.Add(...)` itself; it uses seed-state handles, which for read models are the catalogue specs, not the read-model entities.
- State that can't be reproduced because its only producer is an event that can no longer fire (historical sales against a date already passed, where the real provider emits only on a live webhook) may be seeded by reflection directly, each consumer seeding its own copy. This is the only reason to reflection-seed handler-owned state outside integration tests, and it excludes live or future state, which goes through the event path.

## Check

Name the production write path of every row a seeder inserts, and check that none is an event handler's.
