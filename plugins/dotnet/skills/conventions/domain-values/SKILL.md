---
name: domain-values
description: "Use when representing a small immutable C# value or multi-value result: struct or record, its static factory, or a Try method."
---

# Value semantics and construction

Owns small immutable value representation and construction: the struct-or-class choice, factories and `Try` methods. It has no application-stack prerequisite. Deciding that something is a value is `domain-ddd`.

## Agreed

- Default to a reference record, preferably a `sealed record`, for a small immutable value object or multi-value result. Use a `readonly record struct` only when `default(T)` is genuinely valid, the value isn't held as optional or nullable, and allocation volume matters (per item of a materialized collection, or on a hot path). Keep construction private when ordinary creation canonicalizes the value. Why: a record struct's `default` is always constructible, which breaks a value that must be canonical. Source: Microsoft [choosing between class and struct](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/choosing-between-class-and-struct); Tommy's decision, TJ Agents [`dotnet:domain-values`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/domain/values/SKILL.md).
- Put construction on the type with a static factory. `From` converts an existing external shape (a row, a DTO, a raw string), `Create` builds directly from the value's own parts, and `TryGet…` covers either when construction can fail. A helper that builds or compares the value from outside splits one concept across two places. Source: Tommy's decision, as above.
- A `Try…` method follows the BCL shape: it returns `bool` and yields its result through one `out` parameter, named `TryGet<Thing>` when it fetches one. Annotate a reference-typed result `[MaybeNullWhen(false)]` and an input guard `[NotNullWhen(true)]`. Several values out is one named type chosen by the representation rule above, never several `out` parameters or a tuple. Why: it matches `int.TryParse` and the nullable analysis understands it. Source: Microsoft [`TryParse` pattern](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/exceptions-and-performance); Tommy's decision, as above.
- Use `Try` only where it mirrors an existing BCL member, sits on a hot path where allocating a `Result` is the real cost, and has no error value a caller would branch on. Once a caller needs to know why the lookup failed, return an `Option<T>` or a Result instead (see `error-handling-carriers`). Why: `Try` is a narrow exception to the carrier table, not a second way to spell the same choice. Source: Tommy's decision, as above.

## Check

For a new value type, check that it is a `sealed record` unless the struct conditions all hold, that it is built through its own factory, and that any `Try` method has the BCL shape.
