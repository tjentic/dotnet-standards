---
name: event-dispatch
description: "Use when dispatching domain events from EF Core or reviewing that code: an interceptor, the save boundary, a transaction or outbox enlistment."
---

# EF Core event dispatch

Owns the EF Core persistence adapter that dispatches domain events at the save and transaction boundaries.

`dotnet:domain-events` owns raising events, handler contracts and translation to integration events; transaction ownership is `persistence`.

- The transaction owner begins with changes staged, saves, then commits. `SavedChangesAsync` runs during the save, before commit; `CommitAsync` is the commit boundary. Pre-commit handlers stage outbox rows in that transaction; publish to the bus only through the outbox.

```csharp
var transaction = await context.Database.BeginTransactionAsync(ct).ConfigureAwait(false);
await using (transaction.ConfigureAwait(false))
{
    await context.SaveChangesAsync(ct).ConfigureAwait(false);
    await transaction.CommitAsync(ct).ConfigureAwait(false);
}
```

- Collect events from tracked raisers and clear their collections before dispatch, so a nested save can't dispatch them again. Pre-commit handlers run before the owning transaction commits, and their writes, outbox rows included, enlist in it. Writes in another context need `persistence`'s transaction rules; an interceptor callback alone doesn't make them atomic.
- A `SavingChangesAsync` interceptor is a dispatch point when the adapter establishes that transaction contract. It keeps cancellation and the synchronous and asynchronous save behaviour the application supports, and lets expected failures reach the transaction owner before classification.
- Treat `SavedChangesAsync` as "save completed", not after-commit. After-commit effects belong to the transaction owner or a committed outbox.

## Check

Check that events are cleared before dispatch, pre-commit writes share the owning transaction, and every publish goes through the outbox.
