---
name: event-dispatch
description: Use when dispatching domain events from EF Core, including an interceptor, the save boundary, a transaction, or outbox enlistment.
---

# EF Core event dispatch

Owns the EF Core persistence adapter that dispatches domain events at the save and transaction boundaries. `dotnet:domain-events` owns raising events, handler contracts and the translation to integration events. This convention selects no product-specific dispatcher or outbox. Transaction ownership is `persistence`.

## Agreed

- The transaction owner begins with the changes already staged, saves, then commits. `SavedChangesAsync` runs during the save, while that explicit transaction is still uncommitted, and the later `CommitAsync` is the commit boundary. Stage outbox rows from pre-commit handlers in that same transaction, and add no direct bus publish after either call. Why: only the outbox makes the event and the state change atomic. Source: [EF Core transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions); Tommy's decision, TJ Agents [`efcore:event-dispatch`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/efcore/contract/event-dispatch/SKILL.md).

```csharp
var transaction = await context.Database.BeginTransactionAsync(ct).ConfigureAwait(false);
await using (transaction.ConfigureAwait(false))
{
    await context.SaveChangesAsync(ct).ConfigureAwait(false);
    await transaction.CommitAsync(ct).ConfigureAwait(false);
}
```

- Collect events from tracked raisers and clear their collections before dispatch, so a nested save doesn't dispatch the same events again. Pre-commit handlers run before the owning transaction commits, and their writes, including outbox rows, enlist in that same transaction. An interceptor callback alone doesn't make writes in another context atomic; follow `persistence` for transaction ownership. Source: Tommy's decision, as above.
- A `SavingChangesAsync` interceptor is a possible dispatch point when the adapter establishes that transaction contract. It must keep cancellation and both the synchronous and asynchronous save behaviour the application supports, and expected failures propagate to the transaction owner before they are classified. Source: [SaveChanges interception](https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/interceptors#savechanges-interception); Tommy's decision, as above.
- Treat `SavedChangesAsync` as "the save completed" and not as an after-commit signal, because an explicit or ambient transaction may still be open. True after-commit effects belong to the transaction owner or a committed outbox. Never publish outside the outbox and assume a completed save makes delivery atomic. Why: the transaction can still roll back after the save callback. Source: [EF Core transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions); Tommy's decision, as above.

## Check

For event dispatch, check that events are cleared before dispatch, that pre-commit handlers' writes share the owning transaction, and that no publish bypasses the outbox.
