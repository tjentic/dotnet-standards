---
name: error-handling-carriers
description: Use when choosing a .NET method's return type (Result, UnitResult, Option, nullable, collection or bool), constructing, observing or composing Reunion carriers, or reviewing any of these.
---

# Result and Option carriers

Owns choosing and composing the Reunion `Result` and `Option` carriers across a .NET service.

Applies to projects that select Reunion; turning an expected failure into an exception is `error-handling`.

Use Reunion's `Result`, `Result<TValue>`, `Result<TValue, TError>`, `UnitResult<TError>` and `Option<T>`, with their named cases and extensions, as the only Result, Option, validation and application-error carriers an operation returns. Treat any other carrier (`CSharpFunctionalExtensions`, `FluentResults`, `OneOf`, `ErrorOr`, `LanguageExt`) or older construction style as migration debt.

Reference each Reunion package a project uses directly, at one version across the service. A shared package of your own exposes Reunion's own types, and each consumer that needs the carriers references Reunion itself.

## Choose the smallest truthful carrier

| Operation outcome | Return type |
|---|---|
| Success value or expected, actionable failure | `Result<TValue, TError>` |
| Completion or expected, actionable failure | `UnitResult<TError>` |
| Present or ordinarily absent as an intentional application outcome | `Option<T>` |
| Expected failure, otherwise an optional value | `Result<Option<T>, TError>` |
| Provider, storage, framework, wire, or short local value that may be null | `T?` |
| Zero or more values | `IReadOnlyList<T>`; no matches is an empty list |
| Zero or more values, unique by construction | `IReadOnlySet<T>` |
| No actionable alternate outcome | Plain value, `Task`, or another completion type |
| Capability question only | `bool` |

- Use `Option<T>` for an in-process API whose complete, intentional outcomes are `Some` and `None`. Use `Result<TValue, TError>` when absence is a named failure, needs explaining or sits among other failures.
- Return `[]` when a missing owner, profile, scope or filter only means no values. Wrap a collection in `Option` only when `None` needs different caller behaviour from `Some(empty)`.
- Return `IReadOnlySet<T>` for elements unique by construction (keys, ids from a unique index, a deduplicated projection), so neither side deduplicates.
- Let the exposed responsibility and the caller's decisions pick the carrier, not the project's name. Repository and provider lookups return `T?`; application resolvers, services, domain, module facades and published clients return `Option<T>` for present-or-absent. Moving an operation across that boundary changes its contract and every observer. Commands and queries with named rejections return a Result. A guaranteed value is plain. An optional DTO property is nullable, converted once at that boundary; group values sharing a lifetime into one nullable value object.
- Return `bool` for a real predicate such as `CanAuthenticate`, and a Result, not a `bool` or enum, when the caller has several actions. BCL-shaped `TryGet…` belongs to `domain-values`. Where every expected outcome must look the same to the caller (a login treating a bad credential and an unknown account alike, against account enumeration), return that one outcome.
- A lookup that becomes HTTP 404 may return `Option<T>` when found and absent are the whole contract and the HTTP terminal maps `None` to 404. Use a `NotFound` error case when missing is one of several failures, carries detail or must stay distinguishable beyond that terminal.
- Keep string-error `Result<TValue>` and `Result` to private, low-level flows where a string is the whole contract. Module, application, service and published client operations use an operation-owned `TError` (`error-handling-results`).
- Claim only the real safety: `Option<T>` is a distinct value with a non-null payload that forces conditional extraction; nullable annotations are compiler flow analysis over the same type. Neither stops a caller ignoring the return value or a `TryGetValue` boolean.

## Boundaries

- Use Result and Option only in domain, application, module and published C# client signatures. HTTP DTOs, protobuf messages, integration events and messages, persistence entities and columns, repository queries, configuration and serialized caches carry plain types, each edge mapping the carrier to its own contract.
- Single-item repository lookups return nullable (`Task<TEntity?>`), matching the provider's missing row (`repositories`). Convert to `Option<T>` where present-or-absent crosses a domain, application, module, service or client boundary. Keep `Option<T>` out of EF and repositories, and keep a nullable as `T?` within one local flow rather than wrapping it only to unwrap it. Validators use the result owned by `validation`.

```csharp
public interface IWarehouseReadRepository
{
    Task<WarehouseDetails?> GetDetailsByIdAsync(int warehouseId);
}

public async Task<Option<WarehouseDetails>> GetDetailsByIdAsync(int warehouseId) =>
    await repository.GetDetailsByIdAsync(warehouseId);
```

A command that requires the warehouse returns `Result<WarehouseDetails, UpdateWarehouseError>` with a `WarehouseNotFound` case. A resolver such as `Task<Option<OrderSnapshot>> ResolveSnapshotAsync(int orderId, CancellationToken ct = default)` returns `None` when no usable snapshot resolved, and the caller maps that to its own error or response.

## Construct with target typing

```csharp
Result<User, LookupUserError> failed = new LookupUserError.NotFound();
UnitResult<CreateUserError> completed = new Success();
Option<User> present = user;
Option<User> absent = null;
```

- Construct by target typing: return payloads directly and write `null` for `None`. Use `ToOption()` for nullable value types (`int?`, `Guid?`, nullable tuples), which C# can't convert, or where it reads better inside a larger expression. There is no implicit conversion back to `T?`.
- Name the case (`new Success<string>(value)`, `new Failure<string>(error)`) where value and error types overlap, a broad source type hides the branch, the branch is the point, or C# reports ambiguous operators; Reunion doesn't inspect a boxed value's runtime type. Use a factory (`Result.Success<object, object>(value)`) when there is no target type or inference is unclear. Write clear target-typed returns without local wrapper factories.
- `Some<T>`, `Success<T>` and `Failure<TError>` reject `null`, and `Failure<string>` rejects empty or whitespace, so convert nullable values to Option. Non-generic `Result` and `ValidationResult` have no payload conversion: use named cases or factories.
- `default(Option<T>)` is `None`; every default Result throws when observed or composed, so initialize each Result explicitly.

## Observe and compose

- Read payloads with `Match` at a terminal or where both branches make one expression, `TryGetValue` and `TryGetError` for guard clauses and early returns, and `IsSuccess`, `IsFailure`, `IsSome` or `IsNone` where only the branch matters. There is no throwing `Value`, `Error` or `Unwrap`.
- Compose before the terminal, with the operation that states the caller's policy: `Map` transforms success; `Bind` chains a same-error operation; `MapError` translates an error at an ownership boundary; `Ensure` turns a failed predicate into an owned error; `Tap` and `TapError` run branch side effects; `OrFailure` makes absence a named failure; `OrElse`, `ValueOr` and `ValueOrElse` give Option fallbacks; `Recover` and `RecoverWith` recover expected outcomes only.
- In `MapError`, match every case exhaustively and use the returned error, so a new case can't map wrongly.
- Call the task extensions on `Task<Option<T>>` and `Task<Result<…>>` directly, with `MatchAsync`, `MapAsync`, `BindAsync`, `OrFailureAsync`, `OrElseAsync` or `ValueOrElseAsync` for async callbacks. `await` only when something besides unpacking and rebuilding the carrier needs it. Extract a multi-statement continuation into a private operation whose return type picks `MapAsync` (`Task<TNext>`) or `BindAsync` (`Task<Result<TNext, TError>>`).

```csharp
public Task<Result<Checkout, CheckoutError>> CheckoutAsync(int orderId, int quantity) =>
    orderModule.GetByIdAsync(orderId)
        .OrFailure<Order, CheckoutError>(new CheckoutError.OrderNotFound(orderId))
        .Ensure(
            order => orderValidator.ValidateCheckout(order, quantity),
            errors => new CheckoutError.Invalid(errors))
        .MapAsync(order => CreateCheckoutAsync(order, quantity));
```

- `Sequence` turns same-error Results into one, `Traverse` and `TraverseAsync` map then sequence, and `Combine` collapses unit Results. They fail fast; accumulation is `validation`.
- Use `ValueOr` or `ValueOrElse` for a fallback (`option ?? fallback` doesn't compile). Call `ToNullable()` only at a boundary the carrier must not cross, such as a serialized DTO, protobuf message or framework contract; its projecting overload replaces a final `Map`, and isn't available in a generic method constrained only by `where T : notnull`. Carry absence across an in-process boundary as an Option, so the caller decides rather than a callee branching on a nullable parameter. Use Reunion's operations rather than local `ToNullable`, `GetValueOrDefault` or fallback helpers.

```csharp
RefundResponse? refund = refundOption.ToNullable(value => new RefundResponse(value.RefundId));
```

- Combinators don't catch exceptions: cancellation, dependency failures and faults take the exception path. An adapter turning a known dependency condition into a typed error or explicit exception follows `error-handling-terminals`.
- Where C# 15 `union` is available (`keyed-unions`), Reunion's `net11.0` asset makes Result and Option custom unions. Prefer an exhaustive `switch` when cases drive materially different terminal behaviour (`Some<WarehouseDetails>(var details) => Render(details)`, `None => NotFound()`). The carrier choice is unchanged; repositories, EF, serialization and nullable framework APIs still use `T?`.

## Check

Check that each changed signature's carrier matches the table, no carrier crosses a wire or storage boundary, and no default Result or throwing accessor appears.
