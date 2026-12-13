---
name: seeding-scope
description: Use when writing or reviewing a development or test seeder, a seeding simulator or a fixture that needs seeded data, to decide what may be written directly.
---

# Seeding scope

Owns what a seeder may and may not write directly, the dev and test split, seeding simulators, and the sanctioned exceptions.

Applies to .NET seeders whatever the persistence library. EF Core detail is `efcore:persistence`; building seed state is `seeding-state`.

## Direct writes

- Write directly only data production code writes directly. For data production creates in reaction to an event, outbox message, handler or webhook, drive that same trigger instead of calling `Add` or `AddRange` on its storage.
- Reaction-written data includes: read-model projections and event-synced replicas (anything an `XChangedEvent` handler writes, including a replica named `*Entity`); user rows created from a registration event; profile or membership rows alongside those users or from an invitation-accept flow (only a founding owner membership seeds with its own aggregate); external-provider records such as payout accounts and customer records; inbox, outbox and messaging rows; anything whose only production write is in an integration or domain event handler, outbox dispatcher or webhook handler. An empty table at seed time is expected until the event is processed.
- Before writing a seeder body, open the entity's repository, service or handler to find where production adds it.

## Dev and test seeders

A dev seeder runs in development and E2E through the host's database initializer; a test seeder runs in integration tests only. Fix missing E2E data in a dev seeder.

## Simulators

Give a service run standalone the projection data it would receive in production through a seeding simulator: a small worker host, owned by the producing service, that publishes its canonical integration events on startup and exits, so the consumer's projection handlers run unchanged.

```csharp
public Task SeedAsync(CancellationToken ct = default) =>
    integrationEventPublisher.PublishAsync(seedState.OrderCreated, ct);
```

- The producer owns a seed-contracts package of canonical event records built from its seed state (`seeding-state`), so its seeders and simulator share one source. Its consumers reference it; it references none of them.
- Register the simulator in the consumer's standalone host, not in an umbrella host where the real producer runs.
- Only a data service whose peers don't run gets a simulator; an agnostic adapter service owns no seed catalogue and no simulator.

## Sanctioned exceptions

- A read-model module may ship an `XProjectionTestSeeder` that inserts read-model rows directly, only when it is driven from the same canonical catalogue as the dev and E2E simulator, is a test seeder (dev and E2E keep the event path), and maps each spec through the handler's own `Create(...)` call, field for field. Test code uses seed-state handles, which for read models are the catalogue specs, and calls no `db.XReadModels.Add(...)` itself.
- State whose only producer is an event that can no longer fire (historical sales against a past date, where the provider emits only on a live webhook) may be reflection-seeded directly, each consumer seeding its own copy. This is the only reason to reflection-seed handler-owned state outside integration tests; live or future state uses the event path.

## Check

Name the production write path of every row a seeder inserts and check that none is an event handler's.
