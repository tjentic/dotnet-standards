---
name: persistence
description: "Use when writing EF Core data access: repositories and IQueryable, cancellation, schema and table names, commits and transactions, migrations ownership, or foreign keys to read models."
---

# EF Core persistence

Owns EF Core data-access practice: query surfaces, cancellation, table naming, commits and migrations. It applies to projects that use EF Core. `specification` owns parameterized criteria, `query-building` owns injected query composition, and `concurrency` owns concurrency tokens and row locks. `dotnet:repositories` owns repository names, verbs, return shapes and the boundary to application collaborators. A product's own repository base hierarchy and unit-of-work types belong to that product's standards.

## Agreed

### Query surface and cancellation

- A repository never returns `IQueryable`. Keep filtering, aggregation and projection inside data access; type-to-type conversion and cross-module enrichment belong to the service and its `XMappers` class. Internal builders may return deferred queries to their owning repository under `query-building`, and the repository materializes the result. Why: a repository that returns `IQueryable` hands its caller an unbounded query surface tied to a live context. Source: Tommy's decision, TJ Agents [`efcore:persistence`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/efcore/contract/persistence/SKILL.md).
- Every asynchronous application-service and repository method that can reach I/O takes a `CancellationToken ct = default` and passes it to every awaited call that accepts one. Cancellation propagates as cancellation and is never converted into a Result. Source: Tommy's decision, as above.

### Names and mappers

- Name a persistence module's schema and its tables once, as `const string`s, and reference those constants from the EF configurations instead of a bare literal. Columns need no constants: EF names each column after its property, so a configuration sets one only for a deliberate rename (`HasColumnName("Period_Start")`), and those few stay as inline literals. Why: a renamed table then changes one constant and not many scattered strings. Source: Tommy's decision, as above.
- Await a mapper's prefetch, then project. A mapper is normally `async` because it prefetches a dependency in one batch, not because projecting a row is asynchronous, so await the batch first and project synchronously over the result. Awaiting inside the selector is the defect: it is a round trip per row. Source: Tommy's decision, as above.

### Commit by the number of flushes and contexts

The `DbContext` is the unit of work (`dotnet:unit-of-work`). These cases choose its transaction.

- One context and one flush, the default: EF commits the single save atomically. Source: [EF Core transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions); Tommy's decision, as above.
- One context where the operation needs several `SaveChanges` calls, or needs its reads and writes to share one explicit transaction: run it inside one explicit transaction. Source: Tommy's decision, as above.
- Writes to several contexts inside one service, and only then: an ambient `TransactionScope`, because a single-context transaction can't span them. Source: Tommy's decision, as above.
- Classify an expected write failure inside an ambient scope only in the scope's owner, after rolling the scope back, so the recovery runs against no transaction. A block that classifies the failure and returns normally inside the scope still commits whatever the failed save's pre-commit handlers wrote to the other enlisted contexts. Nested inside another scope, classify nothing and let the failure reach the root. Source: Tommy's decision, as above.

### Exactly one context migrates a table

- Map a table another module owns in the borrowing context and exclude it from that context's migrations, so the schema has exactly one author. The owning module maps the same table with no exclusion, and its migration creates it. Omitting the exclusion in the borrower isn't a harmless duplicate mapping: it is two migrations both claiming the table, one of which fails against a database the other already built. Source: [Excluding tables from migrations](https://learn.microsoft.com/en-us/ef/core/modeling/entity-types); Tommy's decision, as above.

```csharp
// in the BORROWING module's configuration: read-only, never migrated from here
builder.ToTable("SellerRatingProjections", "seller", t => t.ExcludeFromMigrations());
```

- Borrowed means read-only: map it, key it and query it, and don't write through it or add a foreign key to it. Why: only the owning module's writes know the projection's invariants. Source: Tommy's decision, as above.

### Write models carry no foreign key to a read model

- Don't give a write entity a navigation property to a read-model projection. It creates a database foreign key from the write table to the read table, which couples the write model's persistence to the read model's availability and fails while the read table is still empty. If a configuration has `HasOne(o => o.XReadModel).WithMany().HasForeignKey(o => o.XId)`, remove the foreign key and the navigation property, and keep `XId` as a plain column with no constraint. Source: Tommy's decision, as above.

### Persisting seed state

- Persist seed state through a seeder that guards and then saves. `dotnet:seeding-scope` owns what may be seeded, and `dotnet:seeding-state` owns canonical seed state and sentinel selection. This example applies only where a whole-table guard is valid; rows created by events need the specific sentinel those conventions define. Source: Tommy's decision, as above.

```csharp
public async Task SeedAsync(CancellationToken ct)
{
    if (await context.Warehouses.AnyAsync(ct).ConfigureAwait(false)) return;
    context.Warehouses.AddRange(seedData.Warehouses);
    await context.SaveChangesAsync(ct).ConfigureAwait(false);
}
```

## Check

For a data-access change, check that no repository returns `IQueryable`, that every I/O method takes a token, that table names are constants, that only one context migrates each table, and that no write model has a foreign key to a read model.
