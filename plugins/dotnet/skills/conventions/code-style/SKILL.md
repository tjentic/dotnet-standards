---
name: code-style
description: "Use when writing or reviewing general C# style: null checks, populated-later members, braces, optional parameters, repeated literals, or whether a style rule belongs in `.editorconfig`."
---

# C# code style

Owns the general C# style rules every codebase shares. Opinionated conventions have their own skills: `fields` for field spelling, `domain-values` for small value types, `logging` for the `CA1848` rule.

## Agreed

### Enforce by tool where a tool can

- A style rule an analyzer can express goes in the repository's `.editorconfig` at `severity = error`, with one line in prose naming the rule. An existing repository's own `.editorconfig` is authoritative. Why: a rule a machine enforces can't be merged and argued about later. Source: Tommy's decision, TJ Agents [`dotnet:style`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/style/SKILL.md).

### Enums

- An enum is a genuine closed choice. Don't add a one-member enum for possible future variation, and don't encode an unrelated consumer's workflow vocabulary in a lower-level component. When a component supports several modes, accept its own provider-neutral mode from the caller and validate every defined choice. Why: an enum that models a guess becomes a contract nobody can remove. Source: Tommy's decision, as above.

### Null checks

- Test a local variable or parameter directly with `is null` or `is not null`. Don't recapture it with `is { } value`; the second name hides a plain null check. For a nullable value type, use `.Value` inside the guarded branch. Reserve a property-pattern capture for avoiding a repeated full member expression. Why: the variable already has its complete name. Source: Tommy's decision, as above.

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

### Populated-later members

- A non-nullable `string` that something else fills in (a deserialization DTO, a persistence entity, a config-bound options class, an interceptor-stamped column) defaults to `null!`, never `string.Empty`. Use `string.Empty`, never `""`, where an empty string is the real runtime value, such as a `??` fallback or a `GetValueOrDefault`. Why: an empty default makes a missing value look present but blank, while `null!` says something else assigns it before use. Source: Tommy's decision, as above.

```csharp
// CORRECT: the deserializer populates it
public string DisplayName { get; init; } = null!;

// CORRECT: empty string is the real fallback
var kind = metadata.GetValueOrDefault("kind", string.Empty);

// WRONG: a placeholder default pretending to be a value
public string DisplayName { get; init; } = string.Empty;
```

### Braces

- A single-statement body takes no braces, and a deliberately empty block is compact: `catch (OperationCanceledException) { }`. Source: Tommy's decision, as above.

### Optional parameters

- Keep an optional parameter only when call sites pass it positionally and naturally. Once varying one argument forces a call site to name-skip another, prefer, in order: vary the value inline at the one call that needs it (especially in tests, where a self-contained Arrange beats threading a knob through a shared helper), or add a small focused overload. Why: the signature grew and nothing reads more clearly. Source: Tommy's decision, as above.

```csharp
// WRONG: the named argument exists only to skip couponCode
private Task<int> PlaceAsync(int cartId, string? couponCode = null, string buyer = "Test Buyer");
var id = await PlaceAsync(cartId, buyer: "Ada");

// CORRECT: the one caller that needs a distinct buyer does the call inline
await client.PostAsync($"/api/orders/{cartId}", new { buyer = "Ada" });
```

### Repeated literals

- A literal that means something (an event type, a metadata key, a third-party status value, a policy name) becomes a named constant the moment a second call site types it, and every call site references the constant. Group a cohesive vocabulary in one small `static class` named as a plural noun (`PaymentMetadataKeys`, not `PaymentMetadataKey`) at the root of the project that owns it: `public` in the shared contracts project when the value crosses a project boundary, `internal` in the consuming project otherwise. Use one class per vocabulary, never a catch-all `Constants.cs`. Why: two identical literals are a spelling mistake no compiler catches, and a grab-bag file answers "is there a constant for this?" only by reading all of it. Source: Tommy's decision, as above.
- Don't add a constants class for a value already held as the keys of a `FrozenDictionary` or `FrozenSet` translation table (see `mapping`), or for a value whose outcomes are behaviour, which is a keyed strategy (see `keyed-strategies`). Source: Tommy's decision, as above.

```csharp
internal static class PaymentMetadataKeys
{
    public const string OrderId = "order_id";
    public const string TenantId = "tenant_id";
}
```

## Check

For a C# change, check that no rule here is enforceable by `.editorconfig` and left in prose, that a second use of a literal has a constant, and that optional parameters aren't skipped by name.
