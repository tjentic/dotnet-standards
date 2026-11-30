---
name: mapping
description: Use when converting between C# types, writing a mapper or an extension method, or choosing how to convert an enum or lookup table.
---

# Mapping and extensions

Owns type-conversion and receiver-owned pure-operation naming: mapper families and extensions. Shared identifiers follow `naming`, and result shapes follow `dtos`.

## Agreed

### Mapper families

- Place type-to-type conversions in a static `XMappers` class of extension methods named for the target. `X` is the mapped subject and covers its related shapes and both directions, so `PaymentMappers` owns the payment mapping family. Each family has one source owner, and consumers call its conversions directly. `X` is never a payload word: the family that produces `ShipmentDto` is `ShipmentMappers`, and an injected mapper for it is a `ShipmentMapper`. Why: one owner per family keeps a conversion in one place. Source: Tommy's decision, TJ Agents [`dotnet:mapping`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/mapping/SKILL.md).
- A type-to-type conversion is a mapping-family member, never a `Create` on the target contract. Why: a pure data payload has no invariant to guard, and a `Create` that knows the source type leaks mapping into the contract. Source: Tommy's decision, as above.

```csharp
internal static class ShipmentMappers
{
    extension(ShipmentEntity entity)
    {
        public Shipment ToShipment() => new(entity.Id, entity.TrackingReference);
    }
}
```

- Keep asynchronous data loading and use-case orchestration with their own collaborators, and pass the loaded inputs to the pure conversion. Source: Tommy's decision, as above.

### `extension()` blocks

- Write every ordinary extension member in an `extension(Receiver)` block, the C# 14 unified form that also covers properties, indexers and static members and groups them by receiver. Keep receiver-owned members in one `XExtensions` static class; an `XMappers` family may hold one block per related receiver. Don't add a new legacy `public static … (this X x)` method. Use the extension syntax the project's language version supports. Why: one form groups members by receiver instead of repeating the receiver in every signature. Source: Microsoft [extension members](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members); Tommy's decision, as above.
- When you edit an existing extension container, migrate every ordinary member in it so no class mixes `extension()` blocks with legacy `this` parameters. Leave an untouched container legacy until its own sweep and record that as tech debt, rather than half-migrating a class. Source: Tommy's decision, as above.
- The one exception is a declaration contract that requires the receiver in the method signature, such as a source-generated `[LoggerMessage]` method (see `logging`). Source: Tommy's decision, as above.

### Pure conversions and queries

- A pure conversion or derived query with one clear receiver lives with its related operations in `XExtensions`, or in its mapping family when it is a conversion: `value.ToDto()`, `reading.ToNormalized()`, `state.IsTerminal()`. Use the shortest unambiguous domain name at the call site. Intrinsic domain behaviour and value construction belong with the domain type (see `domain-ddd` and `domain-values`). Source: Tommy's decision, as above.

### Conversion mechanics

- Use an exhaustive `switch` for a small closed enum conversion. Use a `FrozenDictionary` or `FrozenSet` for a deterministic table whose entries read best as data, such as provider-status normalization or legal transition edges. Use conditional logic where the outcome depends on contextual validation or calculation. Behaviour selected by a closed key follows `keyed-strategies`. Why: the mechanism should match what the data is. Source: Tommy's decision, as above.

## Check

For a new conversion, check that it sits in its subject's `XMappers` or `XExtensions`, that it uses `extension()` blocks, and that no class mixes block and legacy forms.
