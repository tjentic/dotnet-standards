---
name: domain-values
description: "Use when writing or reviewing a small immutable C# value or multi-value result: choosing struct or record, writing its static factory or a Try method."
---

# Value semantics and construction

Owns small immutable value representation and construction: the struct-or-class choice, factories and `Try` methods.

`domain-ddd` decides that something is a value.

- Represent a small immutable value or multi-value result as a `sealed record`. Use a `readonly record struct` only when `default(T)` is valid, the value isn't held as optional or nullable, and allocation volume matters (per item of a materialized collection, or a hot path). Keep construction private when ordinary creation canonicalizes the value.
- Construct through a static factory on the type: `From` converts an external shape (a row, a DTO, a raw string), `Create` builds from the value's own parts, and `TryGet…` covers either when construction can fail.
- Shape a `Try…` method like the BCL: return `bool` and yield the result through one `out` parameter, named `TryGet<Thing>` when it fetches one. Annotate a reference-typed result `[MaybeNullWhen(false)]` and an input guard `[NotNullWhen(true)]`. Return several values as one named type chosen by the first rule.
- Use `Try` only where it mirrors an existing BCL member, sits on a hot path where allocating a `Result` is the real cost, and has no error a caller would branch on; otherwise return an `Option<T>` or a Result (see `error-handling-carriers`).

## Check

Check that a new value type is a `sealed record` unless the struct conditions all hold, is built through its own factory, and that any `Try` method has the BCL shape.
