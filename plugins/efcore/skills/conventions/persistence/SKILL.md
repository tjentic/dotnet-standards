---
name: persistence
description: "Use when writing, changing or reviewing EF Core data access: a DbContext, repositories and IQueryable, cancellation, schema and table names, commits and transactions, migrations or foreign keys to read models."
---

# EF Core persistence

Owns EF Core data-access practice: query surfaces, cancellation, table naming, commits and migrations.

`specification` owns parameterized criteria, `query-building` injected query composition, `concurrency` tokens and row locks, and `dotnet:repositories` repository names, verbs, return shapes and the application boundary. A product's repository base hierarchy and unit-of-work types belong to its standards.

## Query surface and cancellation

- Return materialized results from repositories, never `IQueryable`. Keep filtering, aggregation and projection in data access; type-to-type conversion and cross-module enrichment belong to the service and its `XMappers`. Internal builders may return deferred queries to their owning repository under `query-building`.
- Give every asynchronous application-service and repository method that can reach I/O `CancellationToken ct = default` and pass it to every awaited call accepting one. Let cancellation propagate as cancellation, not as a Result.

## Names and mappers

- Name a persistence module's schema and tables once as `const string`s referenced from the EF configurations. Leave columns to EF's property names; a deliberate rename (`HasColumnName("Period_Start")`) stays an inline literal.
- Await a mapper's batch prefetch, then project synchronously over the result, never awaiting inside the selector.

## Commits

The `DbContext` is the unit of work (`dotnet:unit-of-work`).

- One context, one flush (the default): rely on EF's atomic save.
- One context with several `SaveChanges` calls, or reads and writes needing one transaction: use one explicit transaction.
- Writes to several contexts in one service, and only then: an ambient `TransactionScope`.
- Classify an expected write failure in an ambient scope only in the scope's owner, after rolling it back, so recovery runs outside any transaction. A nested scope classifies nothing and lets the failure reach the root.

## Migrations

- Exactly one context migrates each table: the owning module maps it without exclusion and its migration creates it. A borrowing context maps it excluded from its migrations, read-only: map, key and query it, with no writes and no foreign key to it.

```csharp
builder.ToTable("SellerRatingProjections", "seller", t => t.ExcludeFromMigrations());
```

## Read-model references

Keep a write entity's reference to a read-model projection as a plain `XId` column, with no navigation property and no foreign key; remove any `HasOne(o => o.XReadModel).WithMany().HasForeignKey(o => o.XId)`.

## Persisting seed state

Persist seed state through a seeder that guards, then saves. `dotnet:seeding-scope` owns what may be seeded and `dotnet:seeding-state` canonical seed state and sentinel selection. Use this whole-table guard only where valid; event-created rows need the sentinel those conventions define.

```csharp
if (await context.Warehouses.AnyAsync(ct).ConfigureAwait(false)) return;
context.Warehouses.AddRange(seedData.Warehouses);
await context.SaveChangesAsync(ct).ConfigureAwait(false);
```

## Check

Check that no repository returns `IQueryable`, every I/O method takes a token, table names are constants, one context migrates each table, and no write model has a foreign key to a read model.
