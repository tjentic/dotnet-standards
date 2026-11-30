---
name: seeding-scope
description: Use when writing a development or test seeder, a seeding simulator, or a fixture that needs seeded data, to decide what may be written directly.
---

# Seeding scope

Owns what a seeder may and may not write directly, the dev and test split, seeding simulators, and the sanctioned exceptions. It applies to .NET development and test seeders whatever the persistence library. EF Core detail is `efcore:persistence`, and how seed state is built is `seeding-state`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:seeding-scope`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/seeding/scope/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### A seeder writes only what production writes directly

- A seeder may only write data that production code writes directly. If production creates the data as a reaction (to an event, an outbox message, a handler firing or a webhook), the seeder drives that same trigger and never bypasses it to write the row. Never write `context.X.Add(...)` or `AddRange(...)` against storage whose entity only a handler writes. The source gives no reason.
- Never seed directly: read-model projections and event-synced replicas (anything a `XChangedEvent` handler writes, including a replica named `*Entity`, because the rule follows how the row is written and not the type suffix); user rows a handler creates in reaction to a registration event; profile or membership rows alongside those users or from an invitation-accept flow (only a founding owner membership seeds with its own aggregate); external-provider records such as payout accounts and customer records; inbox, outbox and messaging rows; and anything else whose only production write sits inside an integration or domain event handler, an outbox dispatcher or a webhook handler. Why: each of these has a production write path that is only ever a reaction. An empty table at seed time isn't a defect, because the event hasn't been processed yet.
- Before writing a seeder body, open the entity's repository, service or handler. If the only production `.Add` or `.AddRange` on that storage sits inside an event handler, the seeder may not write it either; make the trigger fire. The source gives no reason.

### Dev seeder versus test seeder

- A dev seeder runs in development and E2E environments through the host's database initializer. A test seeder runs only in integration tests, never in E2E or dev startup. If an E2E fixture lacks data, the fix is always in a dev seeder. The source gives no reason.

### A standalone host gets the producing service's simulator

- A service run standalone still needs the projection data it would receive in production, or its tables stay empty, the UI shows nothing and dependent E2E scenarios fail. Use a seeding simulator: a small worker host owned by the producing service that publishes its canonical integration events on startup and exits, so the consumer's projection handlers run unchanged. Why: the consumer's projection handlers then run unchanged, with the same code path and the same data shape in both scenarios.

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

- The producer owns a seed-contracts package of canonical event records, built from the seed state (see `seeding-state`). Why: its seeders and the simulator then derive from one source and can't drift. Register the simulator as a resource in the consumer's standalone host, not in an umbrella host where the real producer already runs.
- Dependency direction runs one way: a producer's seed-contracts package is referenced by its consumers and references none of them. A simulator belongs only to a data service whose peers don't run, never to an agnostic adapter service, which owns no seed catalogue and no simulator. The source gives no reason.

### The two sanctioned exceptions

- An integration-test projection seeder may insert read-model rows directly, because booting the producer's bus and handlers in a test host is slow and flaky. A read-model module may ship an `XProjectionTestSeeder` only when all three hold: it is driven from the same canonical seed catalogue as the dev and E2E simulator, so the inserted rows match what the handler path produces; it is a test seeder, so dev and E2E keep the simulator, event and handler path; and it maps each spec through the same `Create(...)` call, field for field, as the handler does. Test code still never calls `db.XReadModels.Add(...)` itself; it uses seed-state handles, which for read models are the catalogue specs and never the read-model entities.
- State that can't be reproduced, because its only producer is an event that can no longer fire, such as historical sales against a date already passed where the real provider emits only on a live webhook, may be seeded by reflection directly. That, not a simulator faking the trigger, is the right tool, and each consumer seeds its own copy. It is the only sanctioned reason to reflection-seed handler-owned state outside integration tests, and it doesn't extend to live or future state, which goes through the event path.

## Check

For each seeder, name the production write path of every row it inserts, and check that none is an event handler's.
