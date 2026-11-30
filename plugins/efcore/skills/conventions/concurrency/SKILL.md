---
name: concurrency
description: "Use when writing an EF Core write that can race: a concurrency token, handling DbUpdateConcurrencyException, a pessimistic row lock, or an advisory lock."
---

# EF Core concurrency

Owns EF Core write concurrency: optimistic tokens, conflict handling, pessimistic row locks and advisory locks. It applies to projects that use EF Core. `dotnet:repositories` owns lock method names, `dotnet:project-layout-modules` owns which module may lock which rows, and `persistence` owns commits and transaction scope.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`efcore:concurrency`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/efcore/contract/concurrency/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### Concurrency is optimistic by default

- Protect a contended write with a concurrency token (on PostgreSQL, Npgsql's `xmin`), and translate `DbUpdateConcurrencyException` into the operation's expected conflict result. Protect an invariant that spans several rows on its aggregate root: version the root, or lock it, so every writer of the invariant contends on one row. Why: EF Core ships optimistic concurrency and no lock API, and a token costs nothing until two writers actually race. Source: [EF Core concurrency](https://learn.microsoft.com/en-us/ef/core/saving/concurrency); [Npgsql concurrency](https://www.npgsql.org/efcore/modeling/concurrency.html).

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

### A row lock is taken in the owning repository

- Take a pessimistic row lock only for a short transaction that is hard to retry, in the repository of the module that owns the rows, never in a service, a handler or another module's repository. Where the product's shared data-access layer provides a query-level lock operator, use it instead of `FromSql`, so no consumer writes lock SQL or table names. Why: a lock outside the owning repository is a lock nobody else knows to take. Source: [Fowler, Implicit Lock](https://martinfowler.com/eaaCatalog/implicitLock.html).

```csharp
public Task<TenantEntity?> GetByIdWithKeyShareLockAsync(Guid tenantId, CancellationToken ct = default) =>
    context.Tenants
        .FromSql($"""SELECT * FROM tenant."Tenants" WHERE "Id" = {tenantId} FOR KEY SHARE""")
        .SingleOrDefaultAsync(ct);
```

- Lock, then load in a separate statement. Why: a locking query that joins returns stale joined rows after a lock wait, because PostgreSQL rechecks only the locked row. Source: [dotnet/efcore#26042](https://github.com/dotnet/efcore/issues/26042); [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html).
- Use the weakest mode that holds the invariant: `FOR KEY SHARE` fences a delete or key change, `FOR NO KEY UPDATE` serializes ordinary updates, and `FOR UPDATE` only when the transaction deletes the row or changes its key. Encode the lock order inside the repository that takes several locks, so no caller can take them in another order. Why: a stronger mode than needed blocks writers the invariant never concerned. Source: [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html).
- When the context enables retries, run the locking transaction inside `context.Database.CreateExecutionStrategy().ExecuteAsync`. Why: a retry replays the whole transaction rather than a statement inside it. Source: [EF Core connection resiliency](https://learn.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency).

### An advisory lock is acquired, never named like a row lock

- Use an advisory lock to guard a resource that isn't a row, such as a number sequence. Name it `Acquire<Resource>LockAsync` and take the transaction-scoped form, so commit or rollback releases it. Why: a `…WithRowLock` name promises a locked row the caller can read, and an advisory lock returns none. Source: [PostgreSQL advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS).

```csharp
public Task AcquireInvoiceNumberLockAsync(Guid tenantId, CancellationToken ct = default) =>
    context.Database.ExecuteSqlAsync($"SELECT pg_advisory_xact_lock(hashtext({tenantId.ToString()}))", ct);
```

## Check

For a contended write, check that it has a concurrency token and maps the conflict, that any lock is taken in the owning repository in the weakest mode, and that an advisory lock is named `Acquire…LockAsync`.
