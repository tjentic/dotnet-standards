---
name: seeding-state
description: Use when building seed state, writing a factory `Seed` method, sharing seed data between a producer, a consumer and tests, or making a seeder safe to rerun.
---

# Seeding state

Owns how seed state is built: constructor-built state, factory `Seed` statics, one canonical model, and idempotency. What a seeder may persist in the first place is `seeding-scope`.

```text
Need:   a seeded Order with a fixed id.
Write:  OrderFactory.Seed(OrderIds.First, customer, total), which chains With(nameof(Order.Id), id)
        over Order.Create and then clears the domain events.
Never:  a Seed static on Order itself, or a seeder assigning to seed state.
```

## Agreed

### Seed state is constructor-built, and seeders only persist

- Make seed state a singleton with a parameterless constructor that builds every entity it exposes from deterministic inputs: ids from a shared identity source, geometry, addresses, names and relationships fixed in the constructor. All properties are get-only. Seeders read from seed state and persist it; they never assign to it. The EF Core example is `efcore:persistence`, and the same ownership rule applies to other persistence implementations. Why: fixed inputs make every run and every test see the same data. Source: Tommy's decision, TJ Agents [`dotnet:seeding-state`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/seeding/state/SKILL.md).
- Put per-aggregate `XFactory.Seed` statics with the domain's factories. A `Seed` chains a reflection `With(nameof(X.Id), id)` over the domain's real `Create` method, so every invariant `Create` enforces still runs, then clears the resulting domain events to suppress outbox publication. A domain entity never carries a `Seed` static itself. Why: it would leak test and infrastructure concerns into the domain. Source: Tommy's decision, as above.

### One canonical seed-state model

- Producer and consumer share one seed-state type: the seeder builds it, the fixture exposes it and the test reads it, so "the confirmed booking" means the same thing at every hop. It is the same type a producer's seeding simulator publishes from. Source: Tommy's decision, as above.
- Where that type and a domain type would collide on a name, separate them by namespace and disambiguate the one file that needs both with a `using` alias. Never add a `Snapshot`, `Source`, mirror, adapter or wrapper type to dodge a collision. Why: a parallel hierarchy has to be updated in lockstep with the real one, drifts silently when it isn't, and then the test's expectation no longer describes what was seeded. Source: Tommy's decision, as above.

### Idempotency and sentinel guards

- Every dev seeder must be safe to run repeatedly against a database that already holds seed data. Use a seed-if-empty helper for bulk inserts, or guard individual rows with an existence check. Source: Tommy's decision, as above.
- Where a cross-service event handler can write to the same table before the seeder runs, don't guard on whole-table existence. Guard on a specific entity only the seeder ever creates. Why: one row created by a race would otherwise skip the whole seed. Source: Tommy's decision, as above.

## Check

For a seeder or seed state, check that it builds through `Create` and `Seed`, that nothing assigns to seed state, and that a rerun against existing data does nothing harmful.
