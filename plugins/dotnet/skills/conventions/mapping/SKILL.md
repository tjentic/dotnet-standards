---
name: mapping
description: Use when converting between C# types, writing a mapper or an extension method, converting an enum or lookup table, or reviewing any of these.
---

# Mapping and extensions

Owns type-conversion and receiver-owned pure-operation naming: mapper families and extensions.

Shared identifiers follow `naming`, and result shapes follow `dtos`.

## Mapper families

- Put type-to-type conversions in a static `XMappers` class of extension methods named for the target, with no `Create` on the target contract. `X` is the mapped subject, not a payload word, covering its related shapes and both directions: the family producing `ShipmentDto` is `ShipmentMappers`, and an injected mapper for it is a `ShipmentMapper`. Each family has one source owner, and consumers call its conversions directly.

```csharp
internal static class ShipmentMappers
{
    extension(ShipmentEntity entity)
    {
        public Shipment ToShipment() => new(entity.Id, entity.TrackingReference);
    }
}
```

- Keep asynchronous loading and use-case orchestration with their own collaborators, passing loaded inputs to the pure conversion.

## `extension()` blocks

- Write every ordinary extension member, including properties, indexers and static members, in a C# 14 `extension(Receiver)` block, grouped by receiver, in the syntax the project's language version supports. Keep receiver-owned members in one `XExtensions` static class; an `XMappers` family may hold one block per related receiver. Write new extensions only as blocks, not legacy `this` parameters.
- When you edit an extension container, migrate all its ordinary members to blocks. Leave an untouched container legacy until its own sweep and record it as tech debt.
- Keep the receiver in the signature where a declaration contract requires it, such as a source-generated `[LoggerMessage]` method (`logging`).

## Pure conversions and queries

Put a pure conversion or derived query with one clear receiver with its related operations in `XExtensions`, or its mapping family for a conversion: `value.ToDto()`, `reading.ToNormalized()`, `state.IsTerminal()`. Use the shortest unambiguous domain name at the call site. Intrinsic domain behaviour and value construction belong with the domain type (`domain-ddd`, `domain-values`).

## Conversion mechanics

- An exhaustive `switch` for a small closed enum conversion.
- A `FrozenDictionary` or `FrozenSet` for a deterministic table that reads best as data, such as provider-status normalization or legal transition edges.
- Conditional logic where the outcome depends on contextual validation or calculation.
- Behaviour selected by a closed key follows `keyed-strategies`.

## Check

Check that each new conversion sits in its subject's `XMappers` or `XExtensions` in `extension()` blocks, and no class mixes block and legacy forms.
