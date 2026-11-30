---
name: error-handling-results
description: Use when declaring or changing an operation's typed error union, its error codes or messages, in a project that selects Reunion and Dunet.
---

# Typed application errors

Owns the shape of a typed, operation-owned error union and its published code. It applies to projects that select Reunion errors and Dunet unions. The choice of carrier is `error-handling-carriers`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:errors-results`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/results/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### The union

- Every `TError` is a closed, operation-owned `XError` union that implements `IError`. Give every expected outcome a natural named case, including cases with no payload. Callers match those cases and never compare catalogue values or parse messages. The source gives no reason.
- Place the error beside its operation, at its widest in-process caller: in the domain when an entity or aggregate operation owns it; in the application layer when every caller is inside the module; in `*.Contracts` for cross-module callers; in a published client contract for cross-service callers. Don't widen a union with outcomes the operation can't produce, and don't create a shared error catalogue, an `ErrorCase` hierarchy, `NotFound<T>` inheritance, `IErrorSet<T>`, marker interfaces or wrapper factories that only rename a case. The source gives no reason.
- Declare the union with Dunet and `EnableImplicitConversions = false`. Derive `Definition` in one exhaustive switch with no discard arm. Why: disabling Dunet's implicit case conversions keeps the result's branch conversions deliberate, and Dunet suppresses `CS8509` only when every declared case is covered, so an added case forces a deliberate definition and test update, while a default arm throws that guarantee away.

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

- A composite case forwards the nested definition: `PaymentFailure(var error) => error.Definition`. The source gives no reason.
- Use the generated full `Match` only where delegates are the natural API, and ordinary `is` patterns where logic inspects selected cases. Use Dunet for error unions only: don't use it to implement the Result or Option carrier, and don't expose generated `Unwrap` or case-specific `MatchX` APIs without a concrete need. Why: Result, validation, errors, transports, persistence and wire formats stay independent of Dunet.

### Definitions and published codes

- Use Reunion's direct `ErrorDefinition` generic factories: `Invalid<TCase>()`, `NotFound<TCase>()`, `Conflict<TCase>()`, `Unauthenticated<TCase>()`, `Forbidden<TCase>()`, `PaymentRequired<TCase>()` and `Validation<TCase>(errors)`. Nest each case directly inside its owning union. Where a free-standing error value can't encode an owner, use the explicit code-and-message overload; never invent a synthetic owner or a local derivation helper. Why: the generic factories derive the owner from the case's immediate declaring type.
- Each non-validation factory has an explicit-message overload. The no-message factory humanizes the case name (`PayerNotFound` becomes `Payer not found.`), so supply a safe message where the case name isn't the whole caller-facing text. What may appear in a message follows `error-handling`.
- The owning error and case names derive a lowercase dot-separated code: repeated leading owner words and a trailing `Case` are ignored, and acronyms and digits split naturally, so `OrderRefundError.OrderNotFound` publishes `order.refund_not_found`. Use `[ErrorCode("...")]` only to keep an already-published code that a rename or an unusual prefix would change; put it on the case, never inherit it from the union, and never add it to every case. Don't add reflection or code generation to reproduce the derivation. Typed error cases never use `[DisplayName]`. The source gives no reason.
- A case's name and semantic kind must agree: `PayerNotFound` uses `NotFound`; an authenticated caller without permission is `Forbidden`; missing or invalid identity is `Unauthenticated`. If the kind changes, rename the case. Why: a name left in place after the kind changes lies about the outcome.

### Tests

- Every union has an exact definition contract test covering every case, with the expected code, message, semantic kind and validation fields written out by hand. Keep the case list explicit, and never derive expectations with the production helper or runtime reflection. Never rename a published code or reuse one for a different meaning. Why: deriving expectations with the production helper or runtime reflection would assert the implementation against itself.

## Check

For a new or changed union, check that its switch has no discard arm, that each case's name matches its kind, that no published code changed, and that its contract test lists every case by hand.
