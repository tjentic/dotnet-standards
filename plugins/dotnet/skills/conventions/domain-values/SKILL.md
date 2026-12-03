---
name: domain-values
description: "Use when representing a small immutable C# value or multi-value result: struct or record, its static factory, or a Try method."
---

# Value semantics and construction

Owns small immutable value representation and construction: the struct-or-class choice, factories and `Try` methods.

Deciding that something is a value is `domain-ddd`.

- Default to a `sealed record` for a small immutable value object or multi-value result. Use a `readonly record struct` only when `default(T)` is valid, the value isn't held as optional or nullable, and allocation volume matters (per item of a materialized collection, or on a hot path). Keep construction private when ordinary creation canonicalizes the value.
- Put construction on the type with a static factory: `From` converts an existing external shape (a row, a DTO, a raw string), `Create` builds from the value's own parts, and `TryGet…` covers either when construction can fail.
- A `Try…` method follows the BCL shape: it returns `bool` and yields its result through one `out` parameter, named `TryGet<Thing>` when it fetches one. Annotate a reference-typed result `[MaybeNullWhen(false)]` and an input guard `[NotNullWhen(true)]`. Several values out is one named type chosen by the first rule, not several `out` parameters or a tuple.
- Use `Try` only where it mirrors an existing BCL member, sits on a hot path where allocating a `Result` is the real cost, and has no error value a caller would branch on. Otherwise return an `Option<T>` or a Result (see `error-handling-carriers`).

## Check

Check that a new value type is a `sealed record` unless the struct conditions all hold, is built through its own factory, and that any `Try` method has the BCL shape.
