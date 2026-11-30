---
name: error-handling-carriers
description: Use when choosing a return type for a .NET operation (Result, UnitResult, Option, nullable, collection or bool), or constructing, observing or composing Reunion carriers.
---

# Result and Option carriers

Owns choosing and composing the Reunion `Result` and `Option` carriers across a .NET service. It applies to projects that select Reunion. Where an expected failure becomes an exception instead is `error-handling`.

Reunion is the single carrier family. It owns `Result`, `Result<TValue>`, `Result<TValue, TError>`, `UnitResult<TError>`, `Option<T>`, their named cases, and the composition, collection and task extensions. Existing code that uses another carrier or an older construction style is migration debt, not precedent.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:errors-carriers`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/carriers/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### Packages

- Reference the Reunion packages a project uses directly rather than transitively, keep every Reunion package in one service on the same version, and never redistribute Reunion through your own shared package. A consumer that needs the carriers references them itself. The source gives no reason.

### Choose the smallest truthful carrier

Pick the return type from the decisions the caller must make.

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

- Use `T?` for provider and framework nullability and short local values. Use `Option<T>` when `Some(T)` and `None` are the complete, intentional outcomes of an in-process API. If absence is a named failure, needs an explanation, or must coexist with other failure cases, use `Result<TValue, TError>`. The source gives no reason.
- A collection already represents absence with an empty collection. Don't return `Option<IReadOnlyList<T>>`, or wrap another zero-or-more collection in `Option`, unless `None` needs different caller behaviour from `Some(empty)`. If a missing owner, profile, scope or filter only means there are no values, return `[]`. Why: two representations of "no items" are ones every caller immediately collapses.
- Declare `IReadOnlySet<T>` where elements are unique by construction: keys, ids from a unique index, an already-deduplicated projection. Why: a caller calling `.Distinct()` on a value it was handed, or a callee guarding against duplicates it cannot receive, is the signature understating its contract.
- The exposed responsibility and the caller's decisions select the carrier, not the project's name. A project called Infrastructure can implement both persistence and application collaborators. Repository and provider lookups return `T?`; application resolver, service, domain, module-facade and published client contracts expose intentional present-or-absent outcomes as `Option<T>`. Moving an operation across that boundary changes its return contract and all its observers. Commands and queries with named rejections use a Result. A guaranteed value stays a plain value, and an optional DTO property stays nullable rather than an Option per field, converted once at that boundary; group values that share a lifetime into one nullable value object. The source gives no reason.
- Use `bool` only for a real predicate such as `CanAuthenticate`; a command must not return `bool` when `false` hides several caller actions. A `TryGet…` in the BCL shape is a narrower exception owned by `domain-values`. Don't manufacture a Result for uniformity when every expected outcome is meant to look the same to the caller, such as a login where a bad credential and an unknown account are both ordinary absence, to avoid an account-enumeration branch.
- A lookup that becomes an HTTP 404 doesn't automatically need a Result. `GetDetailsByIdAsync` may return `Option<T>` when found and absent are the whole application contract and the HTTP terminal owns the `None`-to-404 policy. Use a `NotFound` error case when the missing resource is one of several failures, carries useful detail, or must stay distinguishable outside that terminal. The source gives no reason.
- `Result<TValue>` and non-generic `Result` carry string errors. Keep them for private, low-level flows where a string is the complete local contract; module, application, service and published client operations with expected failures use an operation-owned `TError` (see `error-handling-results`). The source gives no reason.
- Don't overclaim safety. `Option<T>` is a distinct runtime value with a non-null payload, while nullable annotations are compiler flow analysis over the same reference type. Option forces conditional payload extraction but can't stop a caller ignoring the returned value or a `TryGetValue` boolean.

### Boundaries

- Result and Option are in-process vocabulary. They appear in domain, application, module and published C# client signatures, and never in HTTP request or response DTOs, protobuf messages, integration events or messages, persistence entities, columns or repository query contracts, or configuration and serialized cache contracts. Each edge maps the carrier to its own wire or storage contract. The source gives no reason.
- Single-item repository lookups return nullable values such as `Task<TEntity?>`, matching the provider's missing-row contract (see `repositories`). Convert the nullable to `Option<T>` where present-or-absent crosses a domain, application, module, service or client boundary. Don't push `Option<T>` into EF or repository contracts, and don't wrap a nullable only to unwrap it in the same local flow. Validators use the validation result owned by `validation`.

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

A command that requires the warehouse returns an operation-owned `Result<WarehouseDetails, UpdateWarehouseError>` with a named `WarehouseNotFound` case instead. A resolver follows the same boundary: `Task<Option<OrderSnapshot>> ResolveSnapshotAsync(int orderId, CancellationToken ct = default)`, where `None` means no usable snapshot was resolved and the caller maps that to its own error or response.

### Construct with target typing

- Construct by target typing, and use a named case or factory only where the branch is ambiguous. The source gives no reason.

```csharp
Result<User, LookupUserError> found = user;
Result<User, LookupUserError> failed = new LookupUserError.NotFound();

UnitResult<CreateUserError> completed = new Success();
UnitResult<CreateUserError> rejected = new CreateUserError.EmailInUse();

Option<User> present = user;
Option<User> absent = null;
```

- For a target-typed `Option<T>`, return `null` for `None` and return reference-type payloads directly; don't write `new None()` or `Option.None<T>()` where the target type supplies the conversion. C# can't apply the conversion to a nullable value type (`int?`, `Guid?`, a nullable value tuple), so use `ToOption()` there, and where an explicit conversion inside a larger expression reads better. There is deliberately no implicit conversion back to `T?`.
- Use named cases (`new Success<string>(value)`, `new Failure<string>(error)`) where the value and error payload types overlap, a broad source type would hide the intended branch, or the branch is the point. A named case keeps its branch, and Reunion doesn't inspect a boxed value's runtime type to guess; if C# reports ambiguous operators, name the case. Use factories (`Result.Success<object, object>(value)`) when there is no target type or inference is unclear. Don't expand clear target-typed returns into factories, and don't add local wrapper factories around Reunion.
- Payload-bearing `Some<T>`, `Success<T>` and `Failure<TError>` reject `null`, and `Failure<string>` also rejects empty or whitespace, so convert nullable values to Option rather than forcing null into a case. Non-generic `Result` and `ValidationResult` use named cases or factories because they have no raw payload conversion. `default(Option<T>)` is `None`, but every default Result shape is an invalid uninitialized state that throws when observed or composed, so never create, return or treat one as success or failure.

### Observe and compose

- Read payloads through `Match`, `TryGetValue` or `TryGetError`. There is deliberately no throwing `Value`, `Error` or `Unwrap`. Use `Match` at a terminal or where both branches produce one expression, `TryGetValue` and `TryGetError` for a guard clause or early return, and `IsSuccess`, `IsFailure`, `IsSome` and `IsNone` only where the branch matters but its payload doesn't. The source gives no reason.
- Compose before the terminal. `Map` transforms a success value; `Bind` chains a same-error operation and short-circuits failures; `MapError` translates an error at an ownership boundary; `Ensure` turns a failed success predicate into an owned error; `Tap` and `TapError` run branch-specific side effects; `OrFailure` turns an Option into a Result when absence becomes a named failure; `OrElse`, `ValueOr` and `ValueOrElse` supply Option fallbacks; `Recover` and `RecoverWith` express an intentional recovery policy and never hide a fault. Prefer the operation that states the caller's policy over open-coding or renaming it. The source gives no reason.
- Translate typed failures with `MapError`, matching every case exhaustively. Never discard a returned error and construct the failure you think occurred. Why: that loses the operation's actual outcome and lets a newly added case map incorrectly.
- Use the task extensions on `Task<Option<T>>` and `Task<Result<…>>` directly, and `MatchAsync`, `MapAsync`, `BindAsync`, `OrFailureAsync`, `OrElseAsync` or `ValueOrElseAsync` where the callback is itself asynchronous. Don't add an `await` only to unpack and rebuild the same carrier. Where a continuation has several statements, extract a private operation whose return type honestly separates `MapAsync` (`Task<TNext>`) from `BindAsync` (`Task<Result<TNext, TError>>`). The source gives no reason.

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

- For collections, `Sequence` turns many same-error Results into one, `Traverse` and `TraverseAsync` map then sequence, and `Combine` collapses unit Results. They fail fast and don't replace validation accumulation (see `validation`). The source gives no reason.
- `option ?? fallback` doesn't compile and can't be made to, because `??` needs a nullable operand and can't be overloaded. Leave the carrier with `ToNullable()` only at a boundary it must not cross, such as a serialized DTO, a protobuf message or another framework contract. The projecting overload replaces a `Map` just before the exit, and `ToNullable()` isn't available in a generic method constrained only to `where T : notnull`. Don't flatten an Option to carry absence across an in-process boundary, because a nullable parameter the callee branches on is a decision the caller should have made. Don't add local `ToNullable`, `GetValueOrDefault` or fallback helpers. Why: they obscure whether the correct contract was nullable, Option or Result.

```csharp
RefundResponse? refund = refundOption.ToNullable(value => new RefundResponse(value.RefundId));
```

- Composition is fail-fast and combinators don't catch exceptions, so cancellation, dependency failures and faults take the exception path. Where an adapter turns a known dependency condition into a typed error or an explicit dependency exception, see `error-handling-terminals`.
- In a project that can use C# 15's `union` (see `keyed-unions`), Reunion's `net11.0` asset exposes Result and Option as compiler-recognized custom unions, the `[Union]` attribute pattern that [Microsoft's union types reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union) documents. Prefer an exhaustive `switch` when the cases drive materially different terminal behaviour (`Some<WarehouseDetails>(var details) => Render(details)`, `None => NotFound()`). It changes how a value is observed, not which carrier you choose; repositories, EF, serialization and nullable framework APIs still use `T?`.

### Never introduce

- another Result, Option, validation or application-error carrier, including `CSharpFunctionalExtensions`, `FluentResults`, `OneOf`, `ErrorOr` or `LanguageExt`;
- a Result or Option in a wire, event, persistence or serialized DTO;
- a nullable repository contract changed to Option;
- a zero-or-more collection wrapped in Option when `None` means no more than empty;
- a `bool` or enum that collapses caller-actionable outcomes;
- a throwing payload accessor, or a default Result treated as a branch;
- `new None()` or `Option.None<T>()` where a target-typed `null` is clear;
- factory-heavy construction where a raw target-typed payload is unambiguous.

The source gives no reason.

## Check

For a changed signature, check that the carrier matches the table, that no carrier crosses a wire or storage boundary, and that no default Result or throwing accessor appears.
