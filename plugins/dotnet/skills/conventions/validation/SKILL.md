---
name: validation
description: Use when validating input shape with FluentValidation, checking domain eligibility, combining validation into a Reunion Result, or reviewing any of these.
---

# Validation

Owns the split between input-shape validation and domain-eligibility validation, how each is invoked, and how validation composes into a Result.

Applies to projects that use FluentValidation and Reunion validation results. Class names follow `naming`.

## Input shape is FluentValidation

- Validate required, length, range, enum membership, format and per-property conditions with an `AbstractValidator<TRequest>`, registered in the owning module's composition root with `AddValidatorsFromAssemblyContaining<TValidator>(includeInternalTypes: true)`.
- Inside an invariant-owning value or entity, reuse the shared domain guard for required text, then trim and check length in one plainly named non-nullable method. For the few optional inputs, branch at the call site and normalize only the present value.
- Invoke input validation explicitly wherever input arrives: inject `IValidator<TRequest>`, call it, and map the failure into the operation's own carrier. Leave FluentValidation's ASP.NET auto-validation unregistered (`FluentValidation.AspNetCore` is unsupported), so MVC-bound types get their validator injected too.

## Domain eligibility is a hand-written validator

- Check a business precondition involving other aggregates, modules or the clock (an order still open, in stock and inside its cancellation window) with a hand-written validator returning `Reunion.Validation.ValidationResult`, composed into the operation's Result chain rather than treated as an HTTP concern.
- Name a validator `XValidator` for the assessed subject or request (`PlaceOrderRequestValidator`, `OrderValidator`), one top-level type per matching file.

| Validation responsibility | Operation | Result owner |
|---|---|---|
| Input shape under FluentValidation | `Validate` / `ValidateAsync` on `IValidator<T>` | FluentValidation validation result |
| Domain eligibility under Reunion | `ValidateCheckout` / `ValidateCheckoutAsync` on the domain validator | `Reunion.Validation.ValidationResult` |

A validator reports validity and diagnostics about the supplied candidate. A capability question is a `bool` predicate. A collaborator returning a selected or resolved value is a resolver, with the carrier from `error-handling-carriers`. The responsibility and returned outcome, not whether it loads data, decide the contract.

## The `ValidationResult` carrier

`ValidationResult = Valid | Invalid(ValidationErrors)` is the validation facade over `UnitResult<ValidationErrors>`, with an immutable, non-empty invalid payload. `Combine` accumulates independent failures, keeping field keys and message order; its other operations delegate to the inner carrier and fail fast. Keep structured field errors structured.

```csharp
ValidationResult validation = new[] { ValidateName(request.Name), ValidateEmail(request.Email) }.Combine();
```

- `Combine` independent validations where reporting every field failure helps, before entering fail-fast composition. Business operations, dependency calls and state transitions stay fail-fast.
- Carry structured validation in a Result or operation error as `Reunion.Errors.ValidationErrors` itself, with no project-owned carrier, alias or wrapper. `ValidationResult` converts implicitly and losslessly to `UnitResult<ValidationErrors>` for assignments and arguments; Reunion repeats the composition surface on `ValidationResult` because member lookup doesn't follow that conversion. Raw `ValidationErrors` convert into neither branch.

## Map validation into the operation's own error, once

- Map validation into the operation's domain error at the owning operation boundary. Use the validation-aware `Ensure` when the operation keeps a value it already has, `Map` when the next step builds a new value, and `TryGetErrors` or `TryGetFailure` when a standalone guard reads clearest.

```csharp
return orderModule.GetByIdAsync(orderId)
    .OrFailure<Order, CheckoutError>(new CheckoutError.OrderNotFound(orderId))
    .Ensure(
        order => orderValidator.ValidateCheckout(order, quantity),
        errors => new CheckoutError.Invalid(errors));
```

- The owning error union keeps the payload in its definition (`error-handling-results`):

```csharp
public ErrorDefinition Definition => this switch
{
    Invalid(var errors) => ErrorDefinition.Validation<Invalid>(errors)
};
```

## Check

Check that validators are called explicitly, shape and eligibility use the right tool, and field errors reach the caller unflattened.
