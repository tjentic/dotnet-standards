---
name: event-dispatch
description: Use when dispatching domain events from EF Core, including an interceptor, the save boundary, a transaction, or outbox enlistment.
---

# EF Core event dispatch

Owns the EF Core persistence adapter that dispatches domain events at the save and transaction boundaries. `dotnet:domain-events` owns raising events, handler contracts and the translation to integration events. This convention selects no product-specific dispatcher or outbox. Transaction ownership is `persistence`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`efcore:event-dispatch`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/efcore/contract/event-dispatch/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- The transaction owner begins with the changes already staged, saves, then commits. `SavedChangesAsync` runs during the save, while that explicit transaction is still uncommitted, and the later `CommitAsync` is the commit boundary. Stage outbox rows from pre-commit handlers in that same transaction, and add no direct bus publish after either call. Source: [EF Core transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions). The source gives no reason.

```csharp
var transaction = await context.Database.BeginTransactionAsync(ct).ConfigureAwait(false);
await using (transaction.ConfigureAwait(false))
{
    await context.SaveChangesAsync(ct).ConfigureAwait(false);
    await transaction.CommitAsync(ct).ConfigureAwait(false);
}
```

- Collect events from tracked raisers and clear their collections before dispatch. Why: a nested save must not dispatch the same events again. Pre-commit handlers run before the owning transaction commits, and their writes, including outbox rows, enlist in that same transaction. An interceptor callback alone doesn't make writes in another context atomic; follow `persistence` for transaction ownership.
- A `SavingChangesAsync` interceptor is a possible dispatch point when the adapter establishes that transaction contract. It must keep cancellation and both the synchronous and asynchronous save behaviour the application supports, and expected failures propagate to the transaction owner before they are classified. Source: [SaveChanges interception](https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/interceptors#savechanges-interception). The source gives no reason.
- Treat `SavedChangesAsync` as "the save completed" and not as an after-commit signal. True after-commit effects belong to the transaction owner or a committed outbox. Never publish outside the outbox and assume a completed save makes delivery atomic. Why: an explicit or ambient transaction may still be open. Source: [EF Core transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions).

## Check

For event dispatch, check that events are cleared before dispatch, that pre-commit handlers' writes share the owning transaction, and that no publish bypasses the outbox.
