---
name: error-handling-carriers
description: Use when choosing a return type for a .NET operation (Result, UnitResult, Option, nullable, collection or bool), or constructing, observing or composing Reunion carriers.
---

# Result and Option carriers

Owns choosing and composing the Reunion `Result` and `Option` carriers across a .NET service.

Applies to projects that select Reunion. Where an expected failure becomes an exception instead is `error-handling`.

Reunion is the single carrier family: `Result`, `Result<TValue>`, `Result<TValue, TError>`, `UnitResult<TError>`, `Option<T>`, their named cases, and the composition, collection and task extensions. Code using another carrier or an older construction style is migration debt, not precedent.

## Packages

Reference the Reunion packages a project uses directly, keep every Reunion package in one service on the same version, and let a consumer that needs the carriers reference them itself (Reunion is not redistributed through a shared package).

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

- Use `T?` for provider and framework nullability and short local values. Use `Option<T>` when `Some(T)` and `None` are the complete, intentional outcomes of an in-process API. If absence is a named failure, needs an explanation, or must coexist with other failure cases, use `Result<TValue, TError>`.
- A collection represents absence with an empty collection: return `[]` when a missing owner, profile, scope or filter only means there are no values. Wrap a zero-or-more collection in `Option` only when `None` needs different caller behaviour from `Some(empty)`.
- Declare `IReadOnlySet<T>` where elements are unique by construction (keys, ids from a unique index, an already-deduplicated projection), so callers need no `.Distinct()` and callees no duplicate guard.
- The exposed responsibility and the caller's decisions select the carrier, not the project's name (a project called Infrastructure can implement both persistence and application collaborators). Repository and provider lookups return `T?`; application resolver, service, domain, module-facade and published client contracts expose intentional present-or-absent outcomes as `Option<T>`. Moving an operation across that boundary changes its return contract and all its observers. Commands and queries with named rejections use a Result. A guaranteed value is a plain value, and an optional DTO property is nullable, converted once at that boundary; group values that share a lifetime into one nullable value object.
- Use `bool` for a real predicate such as `CanAuthenticate`; a command returns a Result when `false` would hide several caller actions. A `TryGet…` in the BCL shape is the narrower exception owned by `domain-values`. Where every expected outcome should look the same to the caller (a login where a bad credential and an unknown account are both ordinary absence, avoiding an account-enumeration branch), return that one outcome rather than a Result for uniformity.
- A lookup that becomes an HTTP 404 may return `Option<T>` when found and absent are the whole application contract and the HTTP terminal owns the `None`-to-404 policy (`GetDetailsByIdAsync`). Use a `NotFound` error case when the missing resource is one of several failures, carries useful detail, or must stay distinguishable outside that terminal.
- `Result<TValue>` and non-generic `Result` carry string errors. Keep them for private, low-level flows where a string is the complete local contract; module, application, service and published client operations with expected failures use an operation-owned `TError` (see `error-handling-results`).
- Claim only the safety that exists: `Option<T>` is a distinct runtime value with a non-null payload, while nullable annotations are compiler flow analysis over the same reference type. Option forces conditional payload extraction but can't stop a caller ignoring the returned value or a `TryGetValue` boolean.

## Boundaries

- Result and Option are in-process vocabulary. They appear in domain, application, module and published C# client signatures. HTTP request or response DTOs, protobuf messages, integration events or messages, persistence entities, columns or repository query contracts, and configuration and serialized cache contracts carry plain types, each edge mapping the carrier to its own wire or storage contract.
- Single-item repository lookups return nullable values such as `Task<TEntity?>`, matching the provider's missing-row contract (see `repositories`). Convert the nullable to `Option<T>` where present-or-absent crosses a domain, application, module, service or client boundary, with `Option<T>` out of EF and repository contracts and no nullable wrapped only to be unwrapped in the same local flow. Validators use the validation result owned by `validation`.

```csharp
public interface IWarehouseReadRepository
{
    Task<WarehouseDetails?> GetDetailsByIdAsync(int warehouseId);
}

public interface IWarehouseService
{
    Task<Option<WarehouseDetails>> GetDetailsByIdAsync(int warehouseId);
}

public async Task<Option<WarehouseDetails>> GetDetailsByIdAsync(int warehouseId) =>
    await repository.GetDetailsByIdAsync(warehouseId);
```

A command that requires the warehouse returns an operation-owned `Result<WarehouseDetails, UpdateWarehouseError>` with a named `WarehouseNotFound` case. A resolver follows the same boundary: `Task<Option<OrderSnapshot>> ResolveSnapshotAsync(int orderId, CancellationToken ct = default)`, where `None` means no usable snapshot was resolved and the caller maps that to its own error or response.

## Construct with target typing

Construct by target typing, and use a named case or factory only where the branch is ambiguous.

```csharp
Result<User, LookupUserError> found = user;
Result<User, LookupUserError> failed = new LookupUserError.NotFound();

UnitResult<CreateUserError> completed = new Success();
UnitResult<CreateUserError> rejected = new CreateUserError.EmailInUse();

Option<User> present = user;
Option<User> absent = null;
```

- For a target-typed `Option<T>`, write `null` for `None`, not `new None()` or `Option.None<T>()`, and return reference-type payloads directly, wherever the target type converts. C# can't apply the conversion to a nullable value type (`int?`, `Guid?`, a nullable value tuple), so use `ToOption()` there and where an explicit conversion inside a larger expression reads better. There is deliberately no implicit conversion back to `T?`.
- Use named cases (`new Success<string>(value)`, `new Failure<string>(error)`) where the value and error payload types overlap, a broad source type would hide the intended branch, or the branch is the point; Reunion doesn't inspect a boxed value's runtime type, so name the case when C# reports ambiguous operators. Use factories (`Result.Success<object, object>(value)`) when there is no target type or inference is unclear. Clear target-typed returns stay as they are, with no local wrapper factories around Reunion.
- Payload-bearing `Some<T>`, `Success<T>` and `Failure<TError>` reject `null`, and `Failure<string>` also rejects empty or whitespace, so convert nullable values to Option. Non-generic `Result` and `ValidationResult` use named cases or factories because they have no raw payload conversion. `default(Option<T>)` is `None`, but every default Result shape is an invalid uninitialized state that throws when observed or composed; always initialize explicitly.

## Observe and compose

- Read payloads through `Match`, `TryGetValue` or `TryGetError` (there is deliberately no throwing `Value`, `Error` or `Unwrap`). Use `Match` at a terminal or where both branches produce one expression, `TryGetValue` and `TryGetError` for a guard clause or early return, and `IsSuccess`, `IsFailure`, `IsSome` and `IsNone` where the branch matters but its payload doesn't.
- Compose before the terminal. `Map` transforms a success value; `Bind` chains a same-error operation and short-circuits failures; `MapError` translates an error at an ownership boundary; `Ensure` turns a failed success predicate into an owned error; `Tap` and `TapError` run branch-specific side effects; `OrFailure` turns an Option into a Result when absence becomes a named failure; `OrElse`, `ValueOr` and `ValueOrElse` supply Option fallbacks; `Recover` and `RecoverWith` express an intentional recovery policy for expected outcomes only. Prefer the operation that states the caller's policy.
- Translate typed failures with `MapError`, matching every case exhaustively and using the returned error, so a newly added case can't map incorrectly.
- Use the task extensions on `Task<Option<T>>` and `Task<Result<…>>` directly, and `MatchAsync`, `MapAsync`, `BindAsync`, `OrFailureAsync`, `OrElseAsync` or `ValueOrElseAsync` where the callback is itself asynchronous; add an `await` only when something other than unpacking and rebuilding the same carrier needs it. Where a continuation has several statements, extract a private operation whose return type separates `MapAsync` (`Task<TNext>`) from `BindAsync` (`Task<Result<TNext, TError>>`).

```csharp
Result<WarehouseDetails, GetWarehouseError> warehouse = await warehouseService
    .GetDetailsByIdAsync(id)
    .OrFailure<WarehouseDetails, GetWarehouseError>(new GetWarehouseError.WarehouseNotFound())
    .ConfigureAwait(false);

public Task<Result<Checkout, CheckoutError>> CheckoutAsync(int orderId, int quantity) =>
    orderModule.GetByIdAsync(orderId)
        .OrFailure<Order, CheckoutError>(new CheckoutError.OrderNotFound(orderId))
        .Ensure(
            order => orderValidator.ValidateCheckout(order, quantity),
            errors => new CheckoutError.Invalid(errors))
        .MapAsync(order => CreateCheckoutAsync(order, quantity));
```

- For collections, `Sequence` turns many same-error Results into one, `Traverse` and `TraverseAsync` map then sequence, and `Combine` collapses unit Results. They fail fast; accumulation is `validation`.
- `option ?? fallback` can't compile (`??` needs a nullable operand and can't be overloaded). Use `ValueOr` or `ValueOrElse`. Leave the carrier with `ToNullable()` only at a boundary it must not cross, such as a serialized DTO, a protobuf message or another framework contract; its projecting overload replaces a `Map` just before the exit, and it isn't available in a generic method constrained only to `where T : notnull`. Carry absence across an in-process boundary as an Option, because a nullable parameter the callee branches on is a decision the caller should have made. Use Reunion's own operations instead of local `ToNullable`, `GetValueOrDefault` or fallback helpers, which obscure whether the contract was nullable, Option or Result.

```csharp
RefundResponse? refund = refundOption.ToNullable(value => new RefundResponse(value.RefundId));
```

- Composition is fail-fast and combinators don't catch exceptions, so cancellation, dependency failures and faults take the exception path. Where an adapter turns a known dependency condition into a typed error or an explicit dependency exception, see `error-handling-terminals`.
- In a project that can use C# 15's `union` (see `keyed-unions`), Reunion's `net11.0` asset exposes Result and Option as compiler-recognized custom unions. Prefer an exhaustive `switch` when the cases drive materially different terminal behaviour (`Some<WarehouseDetails>(var details) => Render(details)`, `None => NotFound()`). It changes how a value is observed, not which carrier you choose; repositories, EF, serialization and nullable framework APIs still use `T?`.

## Carrier invariants

- Reunion is the only Result, Option, validation and application-error carrier (not `CSharpFunctionalExtensions`, `FluentResults`, `OneOf`, `ErrorOr` or `LanguageExt`).
- Results and Options stay out of wire, event, persistence and serialized DTOs, and repository contracts stay nullable.
- A `bool` or enum never collapses caller-actionable outcomes.
- A default Result is never treated as a branch.

## Check

Check that a changed signature's carrier matches the table, no carrier crosses a wire or storage boundary, and no default Result or throwing accessor appears.
