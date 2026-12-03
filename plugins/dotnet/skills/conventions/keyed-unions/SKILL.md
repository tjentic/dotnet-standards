---
name: keyed-unions
description: Use when behaviour varies by a closed key and the variants have different parameters or return types, resolved as a union through keyed dependency injection.
---

# Keyed unions

Owns the shape for behaviour that varies by a closed key when the variants don't share one signature.

Applies to projects that use Dunet. `keyed-strategies` owns the other half; the two patterns share a registration mechanism, and applying strategy rules to a union problem is the failure this convention prevents.

| | Keyed strategy | Keyed union |
|---|---|---|
| Shape | N implementations of one identical interface | N arms of different shapes |
| Caller | resolves and calls, unaware which it got | matches and does something different per arm |
| Adding a key | register another implementation | usually register against an existing arm |

## An arm for a real difference

Declare a second arm only when the arms differ in parameters or return type. Two arms with identical method headers are one interface with two implementations (the strategy half, inside an arm). This is the most useful review question.

## The key selects, the capability is returned

- Pass the key in and get a capability out, and name the capability in business code, not the key. A key outside the registration block or the factory call is the defect: a `mode` in a handler, mapper, service or `when` guard means the capability didn't reach far enough.

```csharp
var result = fulfilmentFactory.Create(order.Mode) switch
{
    Fulfilment.Fulfil(var fulfil) => fulfil.Fulfil(parcel, order),
    Fulfilment.FulfilToAddress(var fulfil) => fulfil.Fulfil(parcel, order, request.Address)
};
```

- Give the union a noun distinct from every case name (`Fulfilment`), since a case cannot share its enclosing union's name (CS0542).

## The registration block is the partition

Keep the key and the capability together only in the registration block, which reads as how the concern partitions the key. One implementation may serve several keys where the rule is identical. Add the same completeness validation the strategy builder performs, so adding an enum member fails composition instead of throwing in production. A new key registers against an existing arm and changes no call site, where a match on the key would change every one.

```csharp
union.Case<IFulfil>(fulfil => new Fulfilment.Fulfil(fulfil))
    .Use<DigitalFulfil>(FulfilmentMode.Digital)
    .Use<CollectionFulfil>(FulfilmentMode.Collection);

union.Case<IFulfilToAddress>(fulfil => new Fulfilment.FulfilToAddress(fulfil))
    .Use<CourierFulfil>(FulfilmentMode.Courier, FulfilmentMode.Freight);
```

## Rules of the shape

- Match each arm exactly once; an arm matched twice (with and without a `when` guard) means the call site is doing the arm's own branching.
- Put preconditions in validation, not in arm implementations: validate before dispatch so an arm takes a non-nullable parameter and its body is construction only.
- Give arms real payloads: no empty cases, no members-less marker interfaces, and no nullable field standing in for "this case doesn't have one" (a nullable is honest only when the value is pending rather than absent).
- Give differently shaped arms no invented parameter object. A `Candidates` or `Context` record that only carries the union of every arm's inputs, so each arm can ignore what it doesn't need, is the strategy rules applied to a union. No implementation discards a parameter and no match arm discards with `_`; use property access instead of positional deconstruction when an arm needs part of its payload.
- Name an arm as its case type. A C# 15 `union` composes existing case types, such as `union Pet(Cat, Dog, Bird)`, so no wrapper record stands between the arm and its type. Name the union so the arm can take the interface's name; a union named for the operation forces `Operation.Operation`.

## Shared data lives outside the union

Put data every case carries outside the union: a record holding the union, or one named payload parameter per case (cases inherit no base). The cases of a C# 15 `union` are independent types, and a `union` declaration can't declare instance fields or auto-properties. Where a case seems to have nothing of its own, check whether it owns a fact that is currently fetched later.

## Dunet is the interim mechanism

- Until a project can use C# 15's `union` (a preview feature of the upcoming language release, with runtime types in .NET 11), use the `Dunet` source generator: `[Union]` on an abstract partial record with one nested partial record per arm, and its generated `Match` where exhaustiveness matters. `Match` is compiler-checked and a pattern `switch` isn't; a `default: throw new UnreachableException()` shows closure was assumed, not proven. Write the Dunet form so migration is a deletion: arms named as their future case types, no shared state inside the union, no generator-specific conveniences. A native union closes the match and the builder closes the registration, and neither replaces the other.
- Decide implicit conversions per union. Dunet enables them by default and generates payload-to-union conversions for an arm with one uniquely typed property. Enable them where every arm is a single payload of a distinct type that no caller holds loose, such as an arm over an interface resolved from the container. Disable them where an arm wraps a type used generally elsewhere: a `Snapshot(ContractSnapshot)` arm would silently turn a bare snapshot into that arm. Multi-property arms get no conversion, and one arm reachable implicitly while the rest aren't is worse than none. A native union converts from the case, not from a case's payload, so re-decide this at migration.
- Keep the registration projection (`Case<TCase>(Func<TCase, TUnion> create)`), which exists because the generator's wrapper record must be constructed and a native union has none; use no reflection or `Activator` overload in the meantime.

## Avoid

- A classification modelled as a strategy family: three implementations that each discard a parameter to choose between values the caller already holds is a union modelled as a strategy.
- Marker-interface arms: a members-less interface matched to decide which variable the caller reads is a bool wearing a type.
- A second arm for an identical signature.
- `Result<T?, TError>`: a nullable success makes the caller unwrap twice to tell absent from failed; model the absence as a case.
- Matching every arm only to read common data: that data is in the wrong place; move it out of the union.

## Check

Check that every arm differs in signature, no key appears outside the registration block and factory call, and no arm discards a parameter.
