---
name: domain-values
description: "Use when representing a small immutable C# value or multi-value result: struct or record, its static factory, or a Try method."
---

# Value semantics and construction

Owns small immutable value representation and construction: the struct-or-class choice, factories and `Try` methods. It has no application-stack prerequisite. Deciding that something is a value is `domain-ddd`.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:domain-values`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/domain/values/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

- Default to a reference record, preferably a `sealed record`, for a small immutable value object or multi-value result. Use a `readonly record struct` only when `default(T)` is genuinely valid, the value isn't held as optional or nullable, and allocation volume matters (per item of a materialized collection, or on a hot path). Keep construction private when ordinary creation canonicalizes the value. This differs from Microsoft's [guidance on choosing between class and struct](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/choosing-between-class-and-struct), which favours a struct for a small, short-lived, immutable value; the house rule defaults to a reference record. The source gives no reason.
- Put construction on the type with a static factory. `From` converts an existing external shape (a row, a DTO, a raw string), `Create` builds directly from the value's own parts, and `TryGet…` covers either when construction can fail. Why: a helper that builds or compares the value from outside splits one concept across two places.
- A `Try…` method follows the BCL shape: it returns `bool` and yields its result through one `out` parameter, named `TryGet<Thing>` when it fetches one. Annotate a reference-typed result `[MaybeNullWhen(false)]` and an input guard `[NotNullWhen(true)]`. Several values out is one named type chosen by the representation rule above, never several `out` parameters or a tuple. The source gives no reason.
- Use `Try` only where it mirrors an existing BCL member, sits on a hot path where allocating a `Result` is the real cost, and has no error value a caller would branch on. Once a caller needs to know why the lookup failed, return an `Option<T>` or a Result instead (see `error-handling-carriers`). Why: `Try` is a deliberate, narrow exception to the carrier table, not a second way to spell the same choice.

## Check

For a new value type, check that it is a `sealed record` unless the struct conditions all hold, that it is built through its own factory, and that any `Try` method has the BCL shape.
