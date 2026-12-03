---
name: mapping
description: Use when converting between C# types, writing a mapper or an extension method, or choosing how to convert an enum or lookup table.
---

# Mapping and extensions

Owns type-conversion and receiver-owned pure-operation naming: mapper families and extensions.

Shared identifiers follow `naming`, and result shapes follow `dtos`.

## Mapper families

- Place type-to-type conversions in a static `XMappers` class of extension methods named for the target. `X` is the mapped subject and covers its related shapes and both directions, so `PaymentMappers` owns the payment mapping family. Each family has one source owner, and consumers call its conversions directly. `X` is a subject, not a payload word: the family that produces `ShipmentDto` is `ShipmentMappers`, and an injected mapper for it is a `ShipmentMapper`.
- A type-to-type conversion is a mapping-family member; the target contract carries no `Create` for it.

```csharp
internal static class ShipmentMappers
{
    extension(ShipmentEntity entity)
    {
        public Shipment ToShipment() => new(entity.Id, entity.TrackingReference);
    }
}
```

- Keep asynchronous data loading and use-case orchestration with their own collaborators, and pass the loaded inputs to the pure conversion.

## `extension()` blocks

- Write every ordinary extension member in an `extension(Receiver)` block (C# 14; it also covers properties, indexers and static members), grouped by receiver. Keep receiver-owned members in one `XExtensions` static class; an `XMappers` family may hold one block per related receiver. Add no new legacy `public static … (this X x)` method. Use the extension syntax the project's language version supports.
- When you edit an extension container, migrate every ordinary member in it so no class mixes `extension()` blocks with legacy `this` parameters. Leave an untouched container legacy until its own sweep and record it as tech debt.
- The exception is a declaration contract that requires the receiver in the signature, such as a source-generated `[LoggerMessage]` method (see `logging`).

## Pure conversions and queries

A pure conversion or derived query with one clear receiver lives with its related operations in `XExtensions`, or in its mapping family when it is a conversion: `value.ToDto()`, `reading.ToNormalized()`, `state.IsTerminal()`. Use the shortest unambiguous domain name at the call site. Intrinsic domain behaviour and value construction belong with the domain type (see `domain-ddd` and `domain-values`).

## Conversion mechanics

- An exhaustive `switch` for a small closed enum conversion.
- A `FrozenDictionary` or `FrozenSet` for a deterministic table whose entries read best as data, such as provider-status normalization or legal transition edges.
- Conditional logic where the outcome depends on contextual validation or calculation.
- Behaviour selected by a closed key follows `keyed-strategies`.

## Check

Check that a new conversion sits in its subject's `XMappers` or `XExtensions`, uses `extension()` blocks, and that no class mixes block and legacy forms.
