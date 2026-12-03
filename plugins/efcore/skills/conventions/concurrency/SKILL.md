---
name: concurrency
description: "Use when writing an EF Core write that can race: a concurrency token, handling DbUpdateConcurrencyException, a pessimistic row lock, or an advisory lock."
---

# EF Core concurrency

Owns EF Core write concurrency: optimistic tokens, conflict handling, pessimistic row locks and advisory locks.

`dotnet:repositories` owns lock method names, `dotnet:project-layout-modules` owns which module may lock which rows, and `persistence` owns commits and transaction scope.

## Optimistic by default

Protect a contended write with a concurrency token (on PostgreSQL, Npgsql's `xmin`), and translate `DbUpdateConcurrencyException` into the operation's expected conflict result. Protect an invariant spanning several rows on its aggregate root: version the root, or lock it, so every writer contends on one row.

```csharp
builder.Property(membership => membership.Version).IsConcurrencyToken();

try
{
    await context.SaveChangesAsync(ct).ConfigureAwait(false);
}
catch (DbUpdateConcurrencyException)
{
    return MembershipErrors.Superseded;
}
```

## Row locks

- Take a pessimistic row lock only for a short transaction that is hard to retry, in the repository of the module that owns the rows (not in a service, a handler or another module's repository). Where the product's shared data-access layer provides a query-level lock operator, use it instead of `FromSql`, so no consumer writes lock SQL or table names.

```csharp
public Task<TenantEntity?> GetByIdWithKeyShareLockAsync(Guid tenantId, CancellationToken ct = default) =>
    context.Tenants
        .FromSql($"""SELECT * FROM tenant."Tenants" WHERE "Id" = {tenantId} FOR KEY SHARE""")
        .SingleOrDefaultAsync(ct);
```

- Lock, then load in a separate statement; a locking query that joins returns stale joined rows after a lock wait.
- Use the weakest mode that holds the invariant: `FOR KEY SHARE` fences a delete or key change, `FOR NO KEY UPDATE` serializes ordinary updates, `FOR UPDATE` only when the transaction deletes the row or changes its key. Encode the lock order inside the repository that takes several locks.
- When the context enables retries, run the locking transaction inside `context.Database.CreateExecutionStrategy().ExecuteAsync`.

## Advisory locks

Guard a resource that isn't a row, such as a number sequence, with an advisory lock named `Acquire<Resource>LockAsync`, in the transaction-scoped form so commit or rollback releases it.

```csharp
public Task AcquireInvoiceNumberLockAsync(Guid tenantId, CancellationToken ct = default) =>
    context.Database.ExecuteSqlAsync($"SELECT pg_advisory_xact_lock(hashtext({tenantId.ToString()}))", ct);
```

## Check

Check that a contended write has a concurrency token and maps the conflict, any lock is taken in the owning repository in the weakest mode, and an advisory lock is named `Acquire…LockAsync`.
