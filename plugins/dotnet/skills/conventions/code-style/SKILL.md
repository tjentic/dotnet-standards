---
name: code-style
description: "Use when writing or reviewing general C# style: null checks, populated-later members, braces, optional parameters, repeated literals, or whether a style rule belongs in `.editorconfig`."
---

# C# code style

Owns the general C# style rules every codebase shares.

Opinionated conventions have their own skills: `fields` for field spelling, `domain-values` for small value types, `logging` for the `CA1848` rule.

## Enforce by tool where a tool can

Put a style rule an analyzer can express in the repository's `.editorconfig` at `severity = error`. An existing repository's own `.editorconfig` is authoritative.

## Enums

Add an enum for a real, current closed choice, in the vocabulary of its own level rather than a consumer's workflow. A component supporting several modes accepts its own provider-neutral mode from the caller and validates every defined choice.

## Null checks

Test a local or parameter directly with `is null` or `is not null`, using `.Value` inside the guarded branch for a nullable value type. Capture with a property pattern only to avoid repeating a full member expression: `if (request.Context.ActiveTenantId is { } tenantId)`.

## Populated-later members

Default a non-nullable `string` that something else fills in (a deserialization DTO, persistence entity, config-bound options class or interceptor-stamped column) to `null!`. Use `string.Empty`, not `""`, where an empty string is the real runtime value, such as a `??` fallback or a `GetValueOrDefault`.

## Braces

Write a single-statement body without braces, and a deliberately empty block compactly: `catch (OperationCanceledException) { }`.

## Optional parameters

Keep an optional parameter while call sites pass it positionally and naturally. Once a call site must name-skip one argument to vary another, vary the value inline at the one call that needs it (in tests, a self-contained Arrange beats threading a knob through a shared helper), or else add a small focused overload.

```csharp
// Instead of PlaceAsync(cartId, buyer: "Ada") skipping couponCode:
await client.PostAsync($"/api/orders/{cartId}", new { buyer = "Ada" });
```

## Repeated literals

- Make a meaningful literal (event type, metadata key, third-party status value, policy name) a named constant once a second call site types it, and reference the constant everywhere. Group a cohesive vocabulary in one small `static class` with a plural name (`PaymentMetadataKeys`) at the root of the owning project: `public` in the shared contracts project when it crosses a project boundary, `internal` in the consuming project otherwise. Use one class per vocabulary, not a catch-all `Constants.cs`.
- A value already held as keys of a `FrozenDictionary` or `FrozenSet` translation table (`mapping`), or whose outcomes are behaviour (`keyed-strategies`), needs no constants class.

## Check

Check that no rule here an `.editorconfig` could enforce is left in prose, a literal's second use references a constant, and no call name-skips an optional parameter.
