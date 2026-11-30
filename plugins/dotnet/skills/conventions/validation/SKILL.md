---
name: validation
description: Use when validating input shape with FluentValidation, checking domain eligibility, or combining validation into a Reunion Result.
---

# Validation

Owns the split between input-shape validation and domain-eligibility validation, how each is invoked, and how validation composes into a Result. It applies to projects that use FluentValidation and Reunion validation results. Class names follow `naming`.

Two jobs need two tools. Using the wrong one produces either a hand-rolled, worse `MaximumLength`, or validation that silently runs twice.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:validation`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/validation/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### Input shape is FluentValidation

- Validate required, length, range, enum membership, format and per-property conditions with an `AbstractValidator<TRequest>`, registered in the owning module's composition root with `AddValidatorsFromAssemblyContaining<TValidator>(includeInternalTypes: true)`. The source gives no reason.
- Inside an invariant-owning value or entity, reuse the shared domain guard for required text, then trim and check length in one plainly named method. Keep that method non-nullable when required callers have already established the invariant. For the few optional inputs, branch at the call site and normalize only the present value; don't weaken the common method with a nullable input and return to hide those branches. The source gives no reason.
- Invoke input validation explicitly wherever the input arrives: inject `IValidator<TRequest>`, call it, and map the failure into that operation's own carrier. Don't register FluentValidation's ASP.NET auto-validation. Why: FluentValidation's documentation says the `FluentValidation.AspNetCore` pipeline is no longer recommended for new projects and that the package is no longer supported ([ASP.NET Core integration](https://docs.fluentvalidation.net/en/latest/aspnet.html)). This differs from the source, which registered `AddFluentValidationAutoValidation()` service-wide so that MVC actions were validated before they ran and their validators were not injected; the source's rule not to inject a validator for an MVC-bound type goes with it.

### Domain eligibility is a hand-written validator

- A business precondition that involves other aggregates, modules or the clock, such as whether an order is still open, in stock and inside its cancellation window, uses a hand-written validator that returns `ValidationResult` from `Reunion.Validation`. Its result composes into the operation's Result chain, and it isn't an HTTP concern. The source gives no reason.
- Name a validator `XValidator` for the assessed subject or request (`PlaceOrderRequestValidator`, `OrderValidator`), one top-level type per matching file. The source gives no reason.

| Validation responsibility | Operation | Result owner |
|---|---|---|
| Input shape under FluentValidation | `Validate` / `ValidateAsync` on `IValidator<T>` | FluentValidation validation result |
| Domain eligibility under Reunion | `ValidateCheckout` / `ValidateCheckoutAsync` on the domain validator | `Reunion.Validation.ValidationResult` |

- Both report validity and diagnostics about the supplied candidate. A capability question is a `bool` predicate, not a validator. A collaborator that returns a selected or resolved application value uses its resolver contract and the carrier from `error-handling-carriers`. Loading data and checking rules can happen in either implementation; the responsibility and returned outcome decide which contract the caller consumes. The source gives no reason.

### The `ValidationResult` carrier

`ValidationResult = Valid | Invalid(ValidationErrors)`.

- `ValidationResult` is the validation facade over `UnitResult<ValidationErrors>`. It fixes the invalid payload to immutable, non-empty `ValidationErrors`, gives the cases validation vocabulary, and adds `Combine` to accumulate independent failures while keeping field keys and message order. Its other composition operations delegate to the inner carrier and are fail-fast. Never flatten structured field errors into one string. The source gives no reason.

```csharp
ValidationResult validation = new[]
{
    ValidateName(request.Name),
    ValidateEmail(request.Email)
}.Combine();
```

- Use `Combine` only for independent validations where reporting every field failure helps. Business operations, dependency calls and state transitions stay fail-fast. Complete all independent validation and `Combine` it before entering ordinary fail-fast composition. The source gives no reason.
- Use `Reunion.Errors.ValidationErrors` wherever a Result or an operation error carries structured validation. Don't define, alias, wrap or convert through a project-owned validation-error carrier. `ValidationResult` converts implicitly and losslessly to `UnitResult<ValidationErrors>` for assignments and arguments; C# member lookup doesn't follow that conversion, which is why Reunion puts the same composition surface directly on `ValidationResult`. Raw `ValidationErrors` never convert implicitly into a success or failure branch. The source gives no reason.

### Map validation into the operation's own error, once

- Validation doesn't replace the operation's domain error; map it at the owning operation boundary. Where the validator has no success payload and the operation must keep a value it already has, use the validation-aware `Ensure` overload. Use it when a Result already carries the value to keep, `Map` when the next step builds a new value, and `TryGetErrors` or `TryGetFailure` when a standalone guard reads clearest. The source gives no reason.

```csharp
return orderModule.GetByIdAsync(orderId)
    .OrFailure<Order, CheckoutError>(new CheckoutError.OrderNotFound(orderId))
    .Ensure(
        order => orderValidator.ValidateCheckout(order, quantity),
        errors => new CheckoutError.Invalid(errors));
```

- The owning error union keeps the payload in its definition (see `error-handling-results`). The source gives no reason.

```csharp
[Union(EnableImplicitConversions = false)]
public abstract partial record PlaceOrderError : IError
{
    public ErrorDefinition Definition => this switch
    {
        Invalid(var errors) => ErrorDefinition.Validation<Invalid>(errors)
    };

    public partial record Invalid(ValidationErrors Errors);
}
```

## Check

For a new validation path, check that the validator is called explicitly, that shape and eligibility use the right tool, and that field errors reach the caller unflattened.
