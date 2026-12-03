---
name: persistence
description: "Use when writing EF Core data access: repositories and IQueryable, cancellation, schema and table names, commits and transactions, migrations ownership, or foreign keys to read models."
---

# EF Core persistence

Owns EF Core data-access practice: query surfaces, cancellation, table naming, commits and migrations.

`specification` owns parameterized criteria, `query-building` injected query composition, and `concurrency` tokens and row locks. `dotnet:repositories` owns repository names, verbs, return shapes and the boundary to application collaborators. A product's repository base hierarchy and unit-of-work types belong to its standards.

## Query surface and cancellation

- A repository returns no `IQueryable`. Filtering, aggregation and projection stay in data access; type-to-type conversion and cross-module enrichment belong to the service and its `XMappers` class. Internal builders may return deferred queries to their owning repository under `query-building`, and the repository materializes the result.
- Every asynchronous application-service and repository method that can reach I/O takes `CancellationToken ct = default` and passes it to every awaited call that accepts one. Cancellation propagates as cancellation, not as a Result.

## Names and mappers

- Name a persistence module's schema and tables once, as `const string`s, and reference them from the EF configurations. Columns need no constants: EF names each after its property, and a deliberate rename (`HasColumnName("Period_Start")`) stays an inline literal.
- Await a mapper's prefetch, then project synchronously over the result; a mapper is `async` because it prefetches a dependency in one batch. Awaiting inside the selector is a round trip per row.

## Commit by flushes and contexts

The `DbContext` is the unit of work (`dotnet:unit-of-work`).

- One context, one flush (the default): EF commits the single save atomically.
- One context needing several `SaveChanges` calls, or reads and writes in one explicit transaction: run it inside one explicit transaction.
- Writes to several contexts inside one service, and only then: an ambient `TransactionScope`.
- Classify an expected write failure inside an ambient scope only in the scope's owner, after rolling the scope back, so recovery runs against no transaction. Nested inside another scope, classify nothing and let the failure reach the root.

## Exactly one context migrates a table

- Map a table another module owns in the borrowing context and exclude it from that context's migrations. The owning module maps it with no exclusion, and its migration creates it.

```csharp
// in the BORROWING module's configuration: read-only, migrated by the owner
builder.ToTable("SellerRatingProjections", "seller", t => t.ExcludeFromMigrations());
```

- Borrowed means read-only: map it, key it and query it, with no writes through it and no foreign key to it.

## Write models carry no foreign key to a read model

A write entity has no navigation property to a read-model projection. Where a configuration has `HasOne(o => o.XReadModel).WithMany().HasForeignKey(o => o.XId)`, remove the foreign key and navigation property and keep `XId` as a plain column with no constraint.

## Persisting seed state

Persist seed state through a seeder that guards and then saves. `dotnet:seeding-scope` owns what may be seeded, and `dotnet:seeding-state` owns canonical seed state and sentinel selection. The whole-table guard below applies only where it is valid; rows created by events need the sentinel those conventions define.

```csharp
public async Task SeedAsync(CancellationToken ct)
{
    if (await context.Warehouses.AnyAsync(ct).ConfigureAwait(false)) return;
    context.Warehouses.AddRange(seedData.Warehouses);
    await context.SaveChangesAsync(ct).ConfigureAwait(false);
}
```

## Check

Check that no repository returns `IQueryable`, every I/O method takes a token, table names are constants, one context migrates each table, and no write model has a foreign key to a read model.
