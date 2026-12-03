---
name: event-dispatch
description: Use when dispatching domain events from EF Core, including an interceptor, the save boundary, a transaction, or outbox enlistment.
---

# EF Core event dispatch

Owns the EF Core persistence adapter that dispatches domain events at the save and transaction boundaries.

`dotnet:domain-events` owns raising events, handler contracts and the translation to integration events. Transaction ownership is `persistence`.

- The transaction owner begins with the changes already staged, saves, then commits. `SavedChangesAsync` runs during the save while the transaction is uncommitted; `CommitAsync` is the commit boundary. Stage outbox rows from pre-commit handlers in that same transaction, and publish directly to the bus after neither call.

```csharp
var transaction = await context.Database.BeginTransactionAsync(ct).ConfigureAwait(false);
await using (transaction.ConfigureAwait(false))
{
    await context.SaveChangesAsync(ct).ConfigureAwait(false);
    await transaction.CommitAsync(ct).ConfigureAwait(false);
}
```

- Collect events from tracked raisers and clear their collections before dispatch, so a nested save doesn't dispatch them again. Pre-commit handlers run before the owning transaction commits, and their writes, including outbox rows, enlist in that transaction. An interceptor callback alone doesn't make writes in another context atomic; follow `persistence`.
- A `SavingChangesAsync` interceptor is a dispatch point when the adapter establishes that transaction contract. It keeps cancellation and the synchronous and asynchronous save behaviour the application supports, and expected failures reach the transaction owner before they are classified.
- `SavedChangesAsync` means "the save completed", not after-commit. After-commit effects belong to the transaction owner or a committed outbox; publish only through the outbox.

## Check

Check that events are cleared before dispatch, pre-commit handlers' writes share the owning transaction, and no publish bypasses the outbox.
