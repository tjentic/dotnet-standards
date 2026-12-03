---
name: validation
description: Use when validating input shape with FluentValidation, checking domain eligibility, or combining validation into a Reunion Result.
---

# Validation

Owns the split between input-shape validation and domain-eligibility validation, how each is invoked, and how validation composes into a Result.

Applies to projects that use FluentValidation and Reunion validation results. Class names follow `naming`. Two jobs need two tools: FluentValidation for input shape, a hand-written validator for domain eligibility.

## Input shape is FluentValidation

- Validate required, length, range, enum membership, format and per-property conditions with an `AbstractValidator<TRequest>`, registered in the owning module's composition root with `AddValidatorsFromAssemblyContaining<TValidator>(includeInternalTypes: true)`.
- Inside an invariant-owning value or entity, reuse the shared domain guard for required text, then trim and check length in one plainly named non-nullable method (required callers have established the invariant). For the few optional inputs, branch at the call site and normalize only the present value.
- Invoke input validation explicitly wherever the input arrives: inject `IValidator<TRequest>`, call it, and map the failure into that operation's own carrier. Leave FluentValidation's ASP.NET auto-validation unregistered (`FluentValidation.AspNetCore` is no longer supported), which also means MVC-bound types get their validator injected.

## Domain eligibility is a hand-written validator

- A business precondition involving other aggregates, modules or the clock (an order still open, in stock and inside its cancellation window) uses a hand-written validator returning `ValidationResult` from `Reunion.Validation`. Its result composes into the operation's Result chain and is not an HTTP concern.
- Name a validator `XValidator` for the assessed subject or request (`PlaceOrderRequestValidator`, `OrderValidator`), one top-level type per matching file.

| Validation responsibility | Operation | Result owner |
|---|---|---|
| Input shape under FluentValidation | `Validate` / `ValidateAsync` on `IValidator<T>` | FluentValidation validation result |
| Domain eligibility under Reunion | `ValidateCheckout` / `ValidateCheckoutAsync` on the domain validator | `Reunion.Validation.ValidationResult` |

Both report validity and diagnostics about the supplied candidate. A capability question is a `bool` predicate, not a validator. A collaborator that returns a selected or resolved application value uses its resolver contract and the carrier from `error-handling-carriers`. Loading data and checking rules can happen in either implementation; the responsibility and returned outcome decide which contract the caller consumes.

## The `ValidationResult` carrier

`ValidationResult = Valid | Invalid(ValidationErrors)`.

- `ValidationResult` is the validation facade over `UnitResult<ValidationErrors>`: its invalid payload is immutable, non-empty `ValidationErrors`, its cases use validation vocabulary, and `Combine` accumulates independent failures keeping field keys and message order. Its other composition operations delegate to the inner carrier and are fail-fast. Keep structured field errors structured, in every case.

```csharp
ValidationResult validation = new[]
{
    ValidateName(request.Name),
    ValidateEmail(request.Email)
}.Combine();
```

- Use `Combine` for independent validations where reporting every field failure helps, completing and combining them before entering ordinary fail-fast composition. Business operations, dependency calls and state transitions stay fail-fast.
- Use `Reunion.Errors.ValidationErrors` wherever a Result or operation error carries structured validation, with no project-owned validation-error carrier, alias or wrapper. `ValidationResult` converts implicitly and losslessly to `UnitResult<ValidationErrors>` for assignments and arguments (member lookup doesn't follow that conversion, so Reunion puts the same composition surface on `ValidationResult`). Raw `ValidationErrors` convert implicitly into no success or failure branch.

## Map validation into the operation's own error, once

- Map validation into the operation's domain error at the owning operation boundary. Where the validator has no success payload and the operation keeps a value it already has, use the validation-aware `Ensure` overload; use `Map` when the next step builds a new value, and `TryGetErrors` or `TryGetFailure` when a standalone guard reads clearest.

```csharp
return orderModule.GetByIdAsync(orderId)
    .OrFailure<Order, CheckoutError>(new CheckoutError.OrderNotFound(orderId))
    .Ensure(
        order => orderValidator.ValidateCheckout(order, quantity),
        errors => new CheckoutError.Invalid(errors));
```

- The owning error union keeps the payload in its definition (see `error-handling-results`).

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

Check that the validator is called explicitly, shape and eligibility use the right tool, and field errors reach the caller unflattened.
