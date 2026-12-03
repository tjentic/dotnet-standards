---
name: code-style
description: "Use when writing or reviewing general C# style: null checks, populated-later members, braces, optional parameters, repeated literals, or whether a style rule belongs in `.editorconfig`."
---

# C# code style

Owns the general C# style rules every codebase shares.

Opinionated conventions have their own skills: `fields` for field spelling, `domain-values` for small value types, `logging` for the `CA1848` rule.

## Enforce by tool where a tool can

A style rule an analyzer can express goes in the repository's `.editorconfig` at `severity = error`. An existing repository's own `.editorconfig` is authoritative.

## Enums

An enum is a genuine closed choice, added when a real choice exists rather than for possible future variation, and in vocabulary of its own level rather than an unrelated consumer's workflow. When a component supports several modes, accept its own provider-neutral mode from the caller and validate every defined choice.

## Null checks

Test a local variable or parameter directly with `is null` or `is not null` (the name is already complete), and use `.Value` inside the guarded branch for a nullable value type. Reserve a property-pattern capture for avoiding a repeated full member expression.

```csharp
// CORRECT
if (tenantId is not null)
    Load(tenantId.Value);

// CORRECT: avoids repeating the member access
if (request.Context.ActiveTenantId is { } tenantId)
    Load(tenantId);

// WRONG: tenantId is already the complete name
if (tenantId is { } value)
    Load(value);
```

## Populated-later members

A non-nullable `string` that something else fills in (a deserialization DTO, a persistence entity, a config-bound options class, an interceptor-stamped column) defaults to `null!`, which says plainly that something else assigns it before use. Use `string.Empty`, not `""`, where an empty string is the real runtime value, such as a `??` fallback or a `GetValueOrDefault`.

```csharp
// CORRECT: the deserializer populates it
public string DisplayName { get; init; } = null!;

// CORRECT: empty string is the real fallback
var kind = metadata.GetValueOrDefault("kind", string.Empty);

// WRONG: a placeholder default pretending to be a value
public string DisplayName { get; init; } = string.Empty;
```

## Braces

A single-statement body takes no braces, and a deliberately empty block is compact: `catch (OperationCanceledException) { }`.

## Optional parameters

Keep an optional parameter when call sites pass it positionally and naturally. Once varying one argument forces a call site to name-skip another, prefer, in order: varying the value inline at the one call that needs it (a self-contained Arrange in tests beats threading a knob through a shared helper), or a small focused overload.

```csharp
// WRONG: the named argument exists only to skip couponCode
private Task<int> PlaceAsync(int cartId, string? couponCode = null, string buyer = "Test Buyer");
var id = await PlaceAsync(cartId, buyer: "Ada");

// CORRECT: the one caller that needs a distinct buyer does the call inline
await client.PostAsync($"/api/orders/{cartId}", new { buyer = "Ada" });
```

## Repeated literals

- A literal that means something (an event type, a metadata key, a third-party status value, a policy name) becomes a named constant the moment a second call site types it, and every call site references the constant. Group a cohesive vocabulary in one small `static class` named as a plural noun (`PaymentMetadataKeys`, not `PaymentMetadataKey`) at the root of the project that owns it: `public` in the shared contracts project when the value crosses a project boundary, `internal` in the consuming project otherwise. One class per vocabulary, so a lookup reads one small file instead of a catch-all `Constants.cs`.
- A value already held as the keys of a `FrozenDictionary` or `FrozenSet` translation table (see `mapping`) needs no constants class, nor does a value whose outcomes are behaviour, which is a keyed strategy (see `keyed-strategies`).

```csharp
internal static class PaymentMetadataKeys
{
    public const string OrderId = "order_id";
    public const string TenantId = "tenant_id";
}
```

## Check

Check that no rule here is enforceable by `.editorconfig` yet left in prose, a second use of a literal has a constant, and optional parameters aren't skipped by name.
