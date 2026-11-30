---
name: repositories
description: Use when naming a repository or store, naming its query and write methods, or deciding what a repository returns and where application rules belong.
---

# Repository naming and contracts

Owns repository names, query and write verbs, storage return shapes, and the boundary with the application. These conventions apply wherever a project exposes repositories, and need no ORM, tenancy, result library or dispatch architecture. Shared identifiers follow `naming`. EF Core practice is `efcore:persistence` where that plugin applies, and a product's own repository base hierarchy belongs to that product's standards.

```csharp
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task<IReadOnlyList<Order>> GetByCustomerIdAsync(Guid customerId, CancellationToken ct = default);
}
```

## Agreed

### Repository, store and projection

| Word | Use when |
|---|---|
| `OrderRepository` | Collection-like access to entities your own database owns |
| `OrderStore` | An adapter over storage the domain doesn't own as entities: blobs, keys, an identity or authorization store (`IUserStore`, `RoleStore`) |
| `OrderProjection` | A query returns an intermediate shape its caller must still map or enrich; otherwise return the entity or final shape directly |

- Use the word that fits its row. Why: each word tells the reader what kind of storage access the type is. Source: Tommy's decision, TJ Agents [`dotnet:repositories`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/repositories/SKILL.md); ASP.NET Core Identity's `IUserStore` and `RoleStore`.
- A narrower interface can be implemented by an existing repository that owns the capability. The interface's operations decide its capability (read, write or both), including when a query enlists a writable context in an existing transaction. Transaction participation and use by an authorization operation keep that persistence role. Framework-owned repository interfaces keep their framework contracts. Source: Tommy's decision, as above.

### Query and write contracts

| Operation | Name form | Returned contract |
|---|---|---|
| Retrieve one persisted row or projection | `GetByIdAsync`, `GetSummaryByCustomerIdAsync` | The value or `null` when no row matches |
| Retrieve zero or more values | `GetByCustomerIdAsync`, qualified by the returned shape when needed | A read-only collection; no matches is empty |
| Retrieve unique values | `GetExistingIdsAsync` | A read-only set |
| Test existence | `ExistsByCustomerIdAsync` | `bool` |
| Aggregate persisted values | `GetUnreadCountByCustomerIdAsync` | The declared count or aggregate value |
| Stage or perform a write | The selected persistence API's `Add`, `Insert`, `Update`, `Remove` or explicit operation verb | Its staging or completion, or affected-row, contract |

- Return `null` for a missing single row and an empty collection when nothing matches. Choose distinguishing names from the actual parameters and output, and where a single-row and a collection query would have identical names and parameters, show their shape or cardinality in the name. Every asynchronous operation that can reach I/O accepts a cancellation token and passes it on. Why: the storage contract then matches what the provider returns. Source: Tommy's decision, as above.
- Name a query that loads related entities beyond the bare aggregate for the navigations it joins, such as `GetWithLinesAndCustomerByIdAsync`. Don't use a bucket word with no matching type (`GetFullByIdAsync`) or the use case the join serves (`GetForInvoicingByIdAsync`). Why: the name should describe what comes back, not who calls it. Source: Tommy's decision, as above.
- Expose a locking guarantee callers rely on in the name: `GetByIdWithRowLockAsync`, `GetByIdsWithKeyShareLockAsync`. The suffix names the lock taken with the returned rows (`WithRowLock` for the ordinary write lock, `With<Mode>Lock` for any other mode), not the caller's purpose. A composite identity can use an established domain key as a whole, as in `idempotencyKeys.GetByRequestWithRowLockAsync(tenantId, operation, requestId, ct)`. Keep every identity predicate, and spell out component names when they tell different queries apart. Why: the lock is the contract, whatever the caller does next. Source: Tommy's decision, as above.

### Persistence and application boundaries

- Repositories own storage queries, filtering, projection, persistence and the locks and enlistment that support them. Returned shape names follow `dtos`. Source: Tommy's decision, as above.
- Application selection, resolution rules and the interpretation of several persisted inputs belong to an application collaborator, which consumes repository queries and exposes its own operation and outcomes. A project folder named Infrastructure can hold implementations on both sides of this boundary. Why: business rules stay out of the storage layer. Source: Tommy's decision, as above.
- Single-row absence stays nullable in the repository. The consuming application boundary converts it by its own contract: ordinary presence or absence, a named rejection, or a guaranteed value. Projects that select Reunion follow `error-handling-carriers`. Extracting an operation into an application collaborator moves its return contract and caller handling along with its implementation, registration and name, and keeps its locking, cancellation and scope guarantees. Source: Tommy's decision, as above.

## Check

For a repository method, check that its name states the shape and any lock, that absence is `null` or empty, and that application rules sit in an application collaborator.
