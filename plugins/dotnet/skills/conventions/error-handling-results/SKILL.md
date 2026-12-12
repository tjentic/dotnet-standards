---
name: error-handling-results
description: Use when declaring, changing or reviewing an operation's typed error union, its error codes or messages, in a project that selects Reunion and Dunet.
---

# Typed application errors

Owns the shape of a typed, operation-owned error union and its published code.

Applies to projects that select Reunion errors and Dunet unions. The choice of carrier is `error-handling-carriers`.

## The union

- Make every `TError` a closed, operation-owned `XError` union implementing `IError`, with a named case for every expected outcome, including those without payload. Callers match cases, not catalogue values or messages.
- Place the error beside its operation at its widest in-process caller: the domain when an entity or aggregate operation owns it; the application layer when every caller is in the module; `*.Contracts` for cross-module callers; a published client contract for cross-service callers. Include only outcomes the operation can produce: no shared error catalogue, `ErrorCase` hierarchy, `NotFound<T>` inheritance, `IErrorSet<T>`, marker interface or wrapper factory that only renames a case.
- Declare the union with Dunet and `EnableImplicitConversions = false`. Derive `Definition` in one exhaustive switch with no discard arm, so Dunet's `CS8509` suppression makes an added case force a definition and test update.

```csharp
[Union(EnableImplicitConversions = false)]
public abstract partial record PaymentError : IError
{
    public ErrorDefinition Definition => this switch
    {
        PayerNotFound => ErrorDefinition.NotFound<PayerNotFound>(),
        Declined => ErrorDefinition.PaymentRequired<Declined>("The payment was declined."),
        PaymentFailure(var error) => error.Definition
    };

    public partial record PayerNotFound;
    public partial record Declined;
    public partial record PaymentFailure(ProviderError Error);
}
```

- A composite case forwards the nested definition, as `PaymentFailure` does.
- Use the generated full `Match` only where delegates are the natural API, and `is` patterns where logic inspects selected cases. Use Dunet for error unions only, not for the Result or Option carrier, and expose generated `Unwrap` or case-specific `MatchX` APIs only for a concrete need.

## Definitions and published codes

- Use Reunion's `ErrorDefinition` generic factories, `Invalid<TCase>()`, `NotFound<TCase>()`, `Conflict<TCase>()`, `Unauthenticated<TCase>()`, `Forbidden<TCase>()`, `PaymentRequired<TCase>()` and `Validation<TCase>(errors)`, with each case nested directly in its owning union, from which the factories derive the owner. For a free-standing error value that can't encode an owner, use the explicit code-and-message overload, without a synthetic owner or local derivation helper.
- The no-message factory humanizes the case name (`PayerNotFound` becomes `Payer not found.`). Use a non-validation factory's explicit-message overload where the case name isn't the whole caller-facing text; message content follows `error-handling`.
- The owning error and case names derive a lowercase dot-separated code, ignoring repeated leading owner words and a trailing `Case` and splitting acronyms and digits: `OrderRefundError.OrderNotFound` publishes `order.refund_not_found`. Put `[ErrorCode("...")]` on a case only to keep an already-published code that a rename or unusual prefix would change, never on the union or every case. Reproduce the derivation without reflection or code generation, and leave `[DisplayName]` off error cases.
- Name each case for its semantic kind: `PayerNotFound` uses `NotFound`, an authenticated caller without permission is `Forbidden`, missing or invalid identity is `Unauthenticated`. Rename the case when its kind changes.

## Tests

Give every union an exact definition contract test that lists every case and writes out the expected code, message, semantic kind and validation fields by hand, without the production helper or reflection. Keep each published code's spelling and meaning for good.

## Check

Check that each new or changed union's switch has no discard arm, case names match their kinds, no published code changed, and its contract test lists every case by hand.
