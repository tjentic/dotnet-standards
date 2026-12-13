---
name: seeding-state
description: Use when building seed state, writing a factory Seed method, sharing seed data between a producer, a consumer and tests, making a seeder safe to rerun, or reviewing any of these.
---

# Seeding state

Owns how seed state is built: constructor-built state, factory `Seed` statics, one canonical model, and idempotency.

What a seeder may persist is `seeding-scope`.

## Constructor-built state

- Make seed state a singleton whose parameterless constructor builds every entity it exposes from deterministic inputs: ids from a shared identity source, and geometry, addresses, names and relationships fixed in the constructor. Make every property get-only. Seeders read seed state and persist it. The EF Core example is `efcore:persistence`; the rule holds for any persistence.
- Put per-aggregate `XFactory.Seed` statics with the domain's factories, not on the entity. `Seed` chains a reflection `With(nameof(X.Id), id)` over the real `Create`, so its invariants run, then clears the domain events to suppress outbox publication: `OrderFactory.Seed(OrderIds.First, customer, total)`.

## One canonical model

- Producer and consumer share one seed-state type: the seeder builds it, the fixture exposes it, the test reads it, and the producer's seeding simulator publishes from it.
- Where it collides on a name with a domain type, separate them by namespace and use a `using` alias in the one file needing both. Add no `Snapshot`, `Source`, mirror, adapter or wrapper type beside it.

## Idempotency

- Make every dev seeder safe to rerun against a database holding seed data: a seed-if-empty helper for bulk inserts, or an existence check per row.
- Where a cross-service event handler can write the same table before the seeder runs, guard on an entity only the seeder creates, not on whole-table existence.

## Check

Check that seeding builds through `Create` and `Seed`, nothing assigns to seed state, and a rerun against existing data is harmless.
