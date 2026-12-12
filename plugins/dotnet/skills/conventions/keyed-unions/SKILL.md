---
name: keyed-unions
description: Use when writing, reviewing or deciding C# behaviour that varies by a closed key where the variants take different parameters or return types, resolved as a union through keyed dependency injection.
---

# Keyed unions

Owns the shape for behaviour that varies by a closed key when the variants don't share one signature.

Applies to projects that use Dunet. `keyed-strategies` owns variants that share one interface; both use the same registration mechanism.

| | Keyed strategy | Keyed union |
|---|---|---|
| Shape | N implementations of one identical interface | N arms of different shapes |
| Caller | resolves and calls, unaware which it got | matches and does something different per arm |
| Adding a key | register another implementation | usually register against an existing arm |

## Arms

- Declare a second arm only when the arms differ in parameters or return type; identical method headers are one interface with two implementations.
- Pass the key in, get a capability out, and name the capability in business code. The key appears only in the registration block and the factory call.

```csharp
var result = fulfilmentFactory.Create(order.Mode) switch
{
    Fulfilment.Fulfil(var fulfil) => fulfil.Fulfil(parcel, order),
    Fulfilment.FulfilToAddress(var fulfil) => fulfil.Fulfil(parcel, order, request.Address)
};
```

- Name each arm as its case type and the union with a noun distinct from every case (`Fulfilment`), so an arm can take its interface's name. A case can't share its union's name (CS0542).
- Match each arm exactly once; the arm does its own branching, not a `when` guard at the call site.
- Validate preconditions before dispatch, so each arm takes non-nullable parameters and its body only constructs.
- Give each arm a real payload whose members the caller uses. Make a field nullable only when its value is pending; model an absent value, including an absent success, as its own case rather than `Result<T?, TError>`.
- Pass each arm only its own inputs, with no parameter object (`Candidates`, `Context`) carrying every arm's inputs. Every implementation uses every parameter, and every match arm binds its payload; use property access when an arm needs only part of it.
- Model a choice between values the caller already holds as a union, not as a strategy family whose implementations each discard a parameter.
- Put data every case carries outside the union: in a record holding the union, or one named payload parameter per case. A C# 15 `union` composes independent case types (`union Pet(Cat, Dog, Bird)`) and can't declare instance fields or auto-properties. Where a case seems to have nothing of its own, check whether it owns a fact currently fetched later.

## Registration

Keep the key and the capability together only in the registration block, which shows how the concern partitions the key. One implementation may serve several keys with an identical rule. Validate completeness as the strategy builder does, so a new enum member fails composition instead of throwing in production. A new key registers against an existing arm and changes no call site.

```csharp
union.Case<IFulfil>(fulfil => new Fulfilment.Fulfil(fulfil))
    .Use<DigitalFulfil>(FulfilmentMode.Digital)
    .Use<CollectionFulfil>(FulfilmentMode.Collection);

union.Case<IFulfilToAddress>(fulfil => new Fulfilment.FulfilToAddress(fulfil))
    .Use<CourierFulfil>(FulfilmentMode.Courier, FulfilmentMode.Freight);
```

## Dunet until C# 15

- Until the project can use C# 15's `union` (preview, with runtime types in .NET 11), use the `Dunet` source generator: `[Union]` on an abstract partial record with one nested partial record per arm. Use its generated `Match` where exhaustiveness matters; it is compiler-checked, and a pattern `switch` ending in `default: throw new UnreachableException()` only assumes closure. Write it so migration is a deletion: arms named as their future case types, no state inside the union, no generator-specific conveniences. The native union closes the match and the builder closes the registration; keep both.
- Decide implicit conversions per union. Dunet generates them by default for an arm with one uniquely typed property. Enable them where every arm is a single payload of a distinct type no caller holds loose, such as an interface resolved from the container. Disable them where an arm wraps a type used elsewhere, since a `Snapshot(ContractSnapshot)` arm would silently turn a bare snapshot into that arm, and where some arms have several properties and so get none. A native union converts from the case, not its payload: re-decide at migration.
- Keep the registration projection `Case<TCase>(Func<TCase, TUnion> create)` to construct Dunet's wrapper record, with no reflection or `Activator` overload.

## Check

Check that every arm differs in signature, no key appears outside the registration block and factory call, and no arm discards a parameter.
