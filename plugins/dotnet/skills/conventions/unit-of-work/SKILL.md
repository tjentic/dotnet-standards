---
name: unit-of-work
description: Use when writing a C# use case, repository or outbox publisher that stages or saves changes, deciding who commits and what envelope a commit runs in, or reviewing any of these.
---

# Unit of work

Owns who stages, who commits, and the envelope a commit runs in.

With EF Core the `DbContext` is the unit of work; several flushes or contexts follow `efcore:persistence`.

```csharp
public interface IUnitOfWork
{
    Task SaveChangesAsync(CancellationToken ct = default);

    Task<T> ExecuteAsync<T>(Func<CancellationToken, Task<T>> work, CancellationToken ct = default);
}
```

- Repositories and the outbox publisher stage changes in the unit of work, and the use case commits once with `SaveChangesAsync`, so the state change and its outbox rows commit or roll back together.
- `ExecuteAsync` runs caller-supplied work inside the envelope the unit of work owns (transaction bracket, retry, scope) and holds no business logic.
- Cover one service's database per unit of work; other services learn of the change through the outbox.

## Check

Check that a writing use case commits once, stages its outbox rows in the same unit, and that `ExecuteAsync` work holds no business logic.
