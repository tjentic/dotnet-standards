---
name: unit-of-work
description: Use when deciding who stages changes, who commits, or what envelope a commit runs in.
---

# Unit of work

Owns who stages, who commits, and the envelope a commit runs in. With EF Core the `DbContext` is the unit of work, and several flushes or contexts follow `efcore:persistence`.

```csharp
public interface IUnitOfWork
{
    Task SaveChangesAsync(CancellationToken ct = default);

    Task<T> ExecuteAsync<T>(Func<CancellationToken, Task<T>> work, CancellationToken ct = default);
}
```

## Agreed

- Repositories and the outbox publisher stage changes in the unit of work, and the use case commits once with `SaveChangesAsync`. Why: the state change and its outbox rows then commit or roll back together. Source: Fowler [Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html); dotnet/eShop `IUnitOfWork`; Tommy's decision, TJ Agents [`dotnet:unit-of-work`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/unit-of-work/SKILL.md).
- `ExecuteAsync` runs caller-supplied work inside the envelope the unit of work owns (transaction bracket, retry, scope) and holds no business logic. Why: retry and transaction handling stay in one place. Source: EF Core [`IExecutionStrategy`](https://learn.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency); Tommy's decision, as above.
- A unit of work covers one service's database. Other services learn of the change through the outbox. Why: a transaction can't span services. Source: Tommy's decision, as above.

## Check

For a use case that writes, check that it commits once, that the outbox rows are staged in the same unit, and that `ExecuteAsync` work holds no business logic.
