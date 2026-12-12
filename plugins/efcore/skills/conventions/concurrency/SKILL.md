---
name: concurrency
description: "Use when writing or reviewing an EF Core write that can race: a concurrency token, handling DbUpdateConcurrencyException, a pessimistic row lock or an advisory lock."
---

# EF Core concurrency

Owns EF Core write concurrency: optimistic tokens, conflict handling, pessimistic row locks and advisory locks.

`dotnet:repositories` owns lock method names, `dotnet:project-layout-modules` which module may lock which rows, and `persistence` commits and transaction scope.

## Optimistic by default

Protect a contended write with a concurrency token (on PostgreSQL, Npgsql's `xmin`) and translate `DbUpdateConcurrencyException` into the operation's expected conflict result. Protect an invariant spanning several rows on its aggregate root, versioning or locking the root so every writer contends on one row.

```csharp
builder.Property(membership => membership.Version).IsConcurrencyToken();

try { await context.SaveChangesAsync(ct).ConfigureAwait(false); }
catch (DbUpdateConcurrencyException) { return MembershipErrors.Superseded; }
```

## Row locks

- Take a pessimistic row lock only for a short transaction that is hard to retry, in the repository of the module owning the rows. Use the product's shared query-level lock operator where one exists, so no consumer writes lock SQL or table names; otherwise `FromSql`:

```csharp
context.Tenants
    .FromSql($"""SELECT * FROM tenant."Tenants" WHERE "Id" = {tenantId} FOR KEY SHARE""")
    .SingleOrDefaultAsync(ct);
```

- Lock, then load in a separate statement, since a locking query that joins returns stale joined rows after a lock wait.
- Use the weakest mode holding the invariant: `FOR KEY SHARE` fences a delete or key change, `FOR NO KEY UPDATE` serializes ordinary updates, `FOR UPDATE` only when the transaction deletes the row or changes its key. A repository taking several locks encodes their order.
- When the context enables retries, run the locking transaction inside `context.Database.CreateExecutionStrategy().ExecuteAsync`.

## Advisory locks

Guard a non-row resource, such as a number sequence, with a transaction-scoped advisory lock named `Acquire<Resource>LockAsync`, released by commit or rollback.

```csharp
public Task AcquireInvoiceNumberLockAsync(Guid tenantId, CancellationToken ct = default) =>
    context.Database.ExecuteSqlAsync($"SELECT pg_advisory_xact_lock(hashtext({tenantId.ToString()}))", ct);
```

## Check

Check that each contended write has a token and maps the conflict, each lock is in the owning repository in the weakest mode, and advisory locks are named `Acquire…LockAsync`.
