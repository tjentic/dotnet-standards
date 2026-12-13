---
name: repositories
description: Use when writing, naming or reviewing a repository or store, its query and write methods or what it returns, or deciding where its boundary with the application lies, such as where resolution rules over persisted data belong.
---

# Repository naming and contracts

Owns repository names, query and write verbs, storage return shapes, and the boundary with the application.

Applies to any project exposing repositories, whatever its ORM, tenancy, result library or dispatch architecture. Shared identifiers follow `naming`; EF Core practice is `efcore:persistence`; a product's own repository base hierarchy belongs to its standards.

## Repository, store and projection

| Word | Use when |
|---|---|
| `OrderRepository` | Collection-like access to entities your own database owns |
| `OrderStore` | An adapter over storage the domain doesn't own as entities: blobs, keys, an identity or authorization store (`IUserStore`, `RoleStore`) |
| `OrderProjection` | A query returns an intermediate shape its caller must still map or enrich; otherwise return the entity or final shape |

An existing repository that owns a capability may implement a narrower interface for it. The interface's operations set its capability (read, write or both), including a query that enlists a writable context in an existing transaction; transaction participation and use by an authorization operation keep that persistence role. Framework-owned repository interfaces keep their framework contracts.

## Query and write contracts

| Operation | Name form | Returns |
|---|---|---|
| One persisted row or projection | `GetByIdAsync`, `GetSummaryByCustomerIdAsync` | The value, or `null` when none matches |
| Zero or more values | `GetByCustomerIdAsync`, qualified by the returned shape when needed | A read-only collection, empty when none match |
| Unique values | `GetExistingIdsAsync` | A read-only set |
| Existence | `ExistsByCustomerIdAsync` | `bool` |
| An aggregate | `GetUnreadCountByCustomerIdAsync` | The declared count or aggregate |
| A write | The persistence API's `Add`, `Insert`, `Update`, `Remove` or explicit operation verb | Its staging, completion or affected-row contract |

- Distinguish names by the actual parameters and output; where a single-row and a collection query would share name and parameters, show shape or cardinality in the name.
- Give every asynchronous operation that can reach I/O a cancellation token and pass it on.
- Name a query loading related entities for the navigations it joins (`GetWithLinesAndCustomerByIdAsync`), not a bucket word (`GetFullByIdAsync`) or a use case (`GetForInvoicingByIdAsync`).
- Name a lock callers rely on by the lock taken with the returned rows: `WithRowLock` for the ordinary write lock, `With<Mode>Lock` otherwise (`GetByIdsWithKeyShareLockAsync`). An established composite domain key may stand whole (`idempotencyKeys.GetByRequestWithRowLockAsync(tenantId, operation, requestId, ct)`); keep every identity predicate, and spell out components when they tell queries apart.

## Boundaries

- Repositories own storage queries, filtering, projection, persistence, and the locks and enlistment supporting them. Returned shape names follow `dtos`.
- An application collaborator owns selection, resolution rules and interpretation of several persisted inputs: it consumes repository queries and exposes its own operation and outcomes. An Infrastructure folder may hold implementations from both sides.
- Keep single-row absence nullable in the repository; the consuming application boundary converts it by its own contract: presence or absence, a named rejection, or a guaranteed value (with Reunion, `error-handling-carriers`). Moving an operation into an application collaborator moves its return contract and caller handling with its implementation, registration and name, and keeps its locking, cancellation and scope guarantees.

## Check

Check that each method name states the shape and any lock, absence is `null` or empty, and application rules sit in an application collaborator.
