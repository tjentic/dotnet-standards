---
name: error-handling-results
description: Use when declaring or changing an operation's typed error union, its error codes or messages, in a project that selects Reunion and Dunet.
---

# Typed application errors

Owns the shape of a typed, operation-owned error union and its published code.

Applies to projects that select Reunion errors and Dunet unions. The choice of carrier is `error-handling-carriers`.

## The union

- Every `TError` is a closed, operation-owned `XError` union that implements `IError`. Give every expected outcome a named case, including cases with no payload. Callers match those cases, not catalogue values or messages.
- Place the error beside its operation, at its widest in-process caller: in the domain when an entity or aggregate operation owns it; in the application layer when every caller is inside the module; in `*.Contracts` for cross-module callers; in a published client contract for cross-service callers. Include only outcomes the operation can produce, with no shared error catalogue, `ErrorCase` hierarchy, `NotFound<T>` inheritance, `IErrorSet<T>`, marker interface or wrapper factory that only renames a case.
- Declare the union with Dunet and `EnableImplicitConversions = false`. Derive `Definition` in one exhaustive switch with no discard arm: Dunet suppresses `CS8509` only when every case is covered, so an added case forces a deliberate definition and test update.

```csharp
[Union(EnableImplicitConversions = false)]
public abstract partial record PaymentError : IError
{
    public ErrorDefinition Definition => this switch
    {
        PayerNotFound => ErrorDefinition.NotFound<PayerNotFound>(),
        Declined => ErrorDefinition.PaymentRequired<Declined>("The payment was declined."),
        ProviderFailure =>
            ErrorDefinition.Invalid<ProviderFailure>("The payment provider rejected the request.")
    };

    public partial record PayerNotFound;
    public partial record Declined;
    public partial record ProviderFailure(string ProviderCode);
}
```

- A composite case forwards the nested definition: `PaymentFailure(var error) => error.Definition`.
- Use the generated full `Match` only where delegates are the natural API, and ordinary `is` patterns where logic inspects selected cases. Use Dunet for error unions only, not for the Result or Option carrier, and expose no generated `Unwrap` or case-specific `MatchX` API without a concrete need.

## Definitions and published codes

- Use Reunion's direct `ErrorDefinition` generic factories: `Invalid<TCase>()`, `NotFound<TCase>()`, `Conflict<TCase>()`, `Unauthenticated<TCase>()`, `Forbidden<TCase>()`, `PaymentRequired<TCase>()` and `Validation<TCase>(errors)`, with each case nested directly inside its owning union (the factories derive the owner from the immediate declaring type). Where a free-standing error value can't encode an owner, use the explicit code-and-message overload, with no synthetic owner or local derivation helper.
- Each non-validation factory has an explicit-message overload. The no-message factory humanizes the case name (`PayerNotFound` becomes `Payer not found.`); supply a safe message where the case name isn't the whole caller-facing text. What a message may contain follows `error-handling`.
- The owning error and case names derive a lowercase dot-separated code: repeated leading owner words and a trailing `Case` are ignored, and acronyms and digits split naturally, so `OrderRefundError.OrderNotFound` publishes `order.refund_not_found`. Use `[ErrorCode("...")]` only to keep an already-published code that a rename or unusual prefix would change; put it on the case, not inherited from the union nor on every case. Reproduce the derivation with no reflection or code generation, and use no `[DisplayName]` on error cases.
- A case's name and semantic kind agree: `PayerNotFound` uses `NotFound`; an authenticated caller without permission is `Forbidden`; missing or invalid identity is `Unauthenticated`. If the kind changes, rename the case.

## Tests

Every union has an exact definition contract test covering every case, with the expected code, message, semantic kind and validation fields written out by hand and the case list explicit; derive no expectation with the production helper or runtime reflection. A published code is never renamed or reused for a different meaning.

## Check

Check that a new or changed union's switch has no discard arm, each case's name matches its kind, no published code changed, and its contract test lists every case by hand.
