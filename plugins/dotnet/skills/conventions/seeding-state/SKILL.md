---
name: seeding-state
description: Use when building seed state, writing a factory `Seed` method, sharing seed data between a producer, a consumer and tests, or making a seeder safe to rerun.
---

# Seeding state

Owns how seed state is built: constructor-built state, factory `Seed` statics, one canonical model, and idempotency.

What a seeder may persist is `seeding-scope`.

```text
Need:   a seeded Order with a fixed id.
Write:  OrderFactory.Seed(OrderIds.First, customer, total), which chains With(nameof(Order.Id), id)
        over Order.Create and then clears the domain events.
Keep:   Seed on the factory, and seeders reading seed state without assigning to it.
```

## Constructor-built state

- Make seed state a singleton with a parameterless constructor that builds every entity it exposes from deterministic inputs: ids from a shared identity source, and geometry, addresses, names and relationships fixed in the constructor. All properties are get-only. Seeders read from seed state and persist it. The EF Core example is `efcore:persistence`; the same ownership rule applies to other persistence.
- Put per-aggregate `XFactory.Seed` statics with the domain's factories. A `Seed` chains a reflection `With(nameof(X.Id), id)` over the domain's real `Create` method, so every invariant `Create` enforces still runs, then clears the resulting domain events to suppress outbox publication. A domain entity carries no `Seed` static.

## One canonical model

- Producer and consumer share one seed-state type: the seeder builds it, the fixture exposes it and the test reads it. It is the type a producer's seeding simulator publishes from.
- Where that type and a domain type collide on a name, separate them by namespace and disambiguate the one file that needs both with a `using` alias; the shared type stands alone, with no `Snapshot`, `Source`, mirror, adapter or wrapper type beside it.

## Idempotency

- Every dev seeder is safe to run repeatedly against a database that already holds seed data: a seed-if-empty helper for bulk inserts, or an existence check per row.
- Where a cross-service event handler can write to the same table before the seeder runs, guard on a specific entity only the seeder creates, not on whole-table existence.

## Check

Check that a seeder or seed state builds through `Create` and `Seed`, that nothing assigns to seed state, and that a rerun against existing data does nothing harmful.
