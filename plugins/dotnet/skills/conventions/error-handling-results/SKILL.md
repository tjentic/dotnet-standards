---
name: error-handling-results
description: Use when declaring or changing an operation's typed error union, its error codes or messages, in a project that selects Reunion and Dunet.
---

# Typed application errors

Owns the shape of a typed, operation-owned error union and its published code. It applies to projects that select Reunion errors and Dunet unions. The choice of carrier is `error-handling-carriers`.

## Agreed

### The union

- Every `TError` is a closed, operation-owned `XError` union that implements `IError`. Give every expected outcome a natural named case, including cases with no payload. Callers match those cases and never compare catalogue values or parse messages. Why: a closed union lets the compiler check that every outcome is handled. Source: Tommy's decision, TJ Agents [`dotnet:errors-results`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/errors/results/SKILL.md).
- Place the error beside its operation, at its widest in-process caller: in the domain when an entity or aggregate operation owns it; in the application layer when every caller is inside the module; in `*.Contracts` for cross-module callers; in a published client contract for cross-service callers. Don't widen a union with outcomes the operation can't produce, and don't create a shared error catalogue, an `ErrorCase` hierarchy, `NotFound<T>` inheritance, `IErrorSet<T>`, marker interfaces or wrapper factories that only rename a case. Why: a wider union makes callers handle outcomes that can't happen. Source: Tommy's decision, as above.
- Declare the union with Dunet and `EnableImplicitConversions = false`. Derive `Definition` in one exhaustive switch with no discard arm. Why: Dunet suppresses `CS8509` only when every case is covered, so a new case forces a deliberate definition and test update, and a default arm throws that guarantee away. Source: Tommy's decision, as above.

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

- A composite case forwards the nested definition: `PaymentFailure(var error) => error.Definition`. Source: Tommy's decision, as above.
- Use the generated full `Match` only where delegates are the natural API, and ordinary `is` patterns where logic inspects selected cases. Use Dunet for error unions only: don't use it to implement the Result or Option carrier, and don't expose generated `Unwrap` or case-specific `MatchX` APIs without a concrete need. Why: Result, validation, transports, persistence and wire formats stay independent of Dunet. Source: Tommy's decision, as above.

### Definitions and published codes

- Use Reunion's direct `ErrorDefinition` generic factories: `Invalid<TCase>()`, `NotFound<TCase>()`, `Conflict<TCase>()`, `Unauthenticated<TCase>()`, `Forbidden<TCase>()`, `PaymentRequired<TCase>()` and `Validation<TCase>(errors)`. Nest each case directly inside its owning union, because the factories derive the owner from the case's immediate declaring type. Where a free-standing error value can't encode an owner, use the explicit code-and-message overload; never invent a synthetic owner or a local derivation helper. Source: Tommy's decision, as above.
- Each non-validation factory has an explicit-message overload. The no-message factory humanizes the case name (`PayerNotFound` becomes `Payer not found.`), so supply a safe message where the case name isn't the whole caller-facing text. Never publish exception messages, provider detail, SQL, stack traces, secrets or unreviewed identifiers. Why: they leak internals to callers. Source: Tommy's decision, as above.
- The owning error and case names derive a lowercase dot-separated code: repeated leading owner words and a trailing `Case` are ignored, and acronyms and digits split naturally, so `OrderRefundError.OrderNotFound` publishes `order.refund_not_found`. Use `[ErrorCode("...")]` only to keep an already-published code that a rename or an unusual prefix would change; put it on the case, never inherit it from the union, and never add it to every case. Don't add reflection or code generation to reproduce the derivation. Typed error cases never use `[DisplayName]`. Why: a published code is a contract, and one derivation keeps it predictable. Source: Tommy's decision, as above.
- A case's name and semantic kind must agree: `PayerNotFound` uses `NotFound`; an authenticated caller without permission is `Forbidden`; missing or invalid identity is `Unauthenticated`. If the kind changes, rename the case. Why: a name that lies about the outcome misleads every caller. Source: Tommy's decision, as above.

### Tests

- Every union has an exact definition contract test covering every case, with the expected code, message, semantic kind and validation fields written out by hand. Keep the case list explicit, and never derive expectations with the production helper or runtime reflection. Never rename a published code or reuse one for a different meaning. Why: deriving expectations from the implementation asserts it against itself. Source: Tommy's decision, as above.

## Check

For a new or changed union, check that its switch has no discard arm, that each case's name matches its kind, that no published code changed, and that its contract test lists every case by hand.
