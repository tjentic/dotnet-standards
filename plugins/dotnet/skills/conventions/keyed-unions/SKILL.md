---
name: keyed-unions
description: Use when behaviour varies by a closed key and the variants have different parameters or return types, resolved as a union through keyed dependency injection.
---

# Keyed unions

Owns the shape for behaviour that varies by a closed key when the variants don't share one signature. It applies to projects that use Dunet. `keyed-strategies` owns the other half. The two are different patterns that share a registration mechanism, and applying the strategy rules to a union problem is the failure this convention exists to prevent.

| | Keyed strategy | Keyed union |
|---|---|---|
| Shape | N implementations of one identical interface | N arms of different shapes |
| Caller | resolves and calls, never knowing which it got | matches and does something different per arm |
| Adding a key | register another implementation | usually register against an existing arm |

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:keyed-unions`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/keyed/unions/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### Declare an arm only for a real difference

- Declare a second arm only when the arms differ in parameters or return type. Two arms with identical method headers are one interface with two implementations, which is the strategy half doing its job inside an arm. This is the most useful review question.

### The key selects, the capability is returned

- Pass the key in and get a capability out, and name the capability in business code, never the key. A key that appears outside the registration block or the factory call is the defect; a `mode` in a handler, mapper, service or `when` guard means the capability didn't reach far enough. Why: the key then crosses exactly one boundary, registration into the factory, and reaches nothing else.

```csharp
var result = fulfilmentFactory.Create(order.Mode) switch
{
    Fulfilment.Fulfil(var fulfil) => fulfil.Fulfil(parcel, order),
    Fulfilment.FulfilToAddress(var fulfil) => fulfil.Fulfil(parcel, order, request.Address)
};
```

- Give the union a noun distinct from every case name (`Fulfilment`), Why: a case cannot share its enclosing union's name (CS0542).

### The registration block is the partition

- Keep the key and the capability together only in the registration block, which then reads as how the concern partitions the key. One implementation may serve several keys where the rule is identical. Add the same completeness validation the strategy builder performs, so adding an enum member fails composition instead of throwing in production. Why: arms grow with capabilities, which are bounded and grow slowly, while keys grow with the product; a new key registers against an existing arm and changes no call site, where a match on the key would change every one.

```csharp
union.Case<IFulfil>(fulfil => new Fulfilment.Fulfil(fulfil))
    .Use<DigitalFulfil>(FulfilmentMode.Digital)
    .Use<CollectionFulfil>(FulfilmentMode.Collection);

union.Case<IFulfilToAddress>(fulfil => new Fulfilment.FulfilToAddress(fulfil))
    .Use<CourierFulfil>(FulfilmentMode.Courier, FulfilmentMode.Freight);
```

### Rules of the shape

- Match each arm exactly once. An arm matched twice, once with a `when` guard and once without, means the call site is doing the arm's own branching.
- Put preconditions in validation, not in arm implementations. Validate before dispatch so an arm takes a non-nullable parameter and its body is construction only; an implementation that opens with an `if` is usually a validation step in the wrong layer.
- Give arms real payloads: no empty cases, no members-less marker interfaces, and no nullable field standing in for "this case doesn't have one". A nullable is honest only when the value is pending rather than absent. The source gives no reason.
- Never invent a parameter object to give differently shaped arms one signature. A `Candidates` or `Context` record whose only job is to carry the union of every arm's inputs, so each arm can ignore what it doesn't need, is the strategy rules applied to a union and brings back the discarded parameters. No implementation discards a parameter, and no match arm discards with `_`; use property access instead of positional deconstruction when an arm needs part of its payload.
- Name an arm as its case type. A C# 15 `union` composes existing case types, such as `union Pet(Cat, Dog, Bird)`, so no wrapper record stands between the arm and its type, and any divergence now is a rename later. Name the union so the arm can take the interface's name; a union named for the operation forces `Operation.Operation`. Source: [Microsoft's union types reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union).

### Shared data lives outside the union

- Put data that every case carries outside the union: a record holding the union, or one named payload parameter per case, never a base that cases inherit. Why: the cases of a C# 15 `union` are independent types, and a `union` declaration can't declare instance fields or auto-properties ([Microsoft's union types reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union)). The source's own reason, that union member providers are proposed but not implemented, doesn't match that page, which documents providers as the way a union supplies its creation, `Value` and `TryGetValue` members and not as members shared by every case. A generator may offer shared properties today, but the language won't. Where a case seems to have nothing of its own, check whether it owns a fact that is currently fetched later.

### Dunet is the interim mechanism

- Until a project can use C# 15's `union`, use the `Dunet` source generator. Microsoft documents `union` as a preview feature of the upcoming language release, with its runtime types in .NET 11 ([Microsoft's union types reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union)). Use `[Union]` on an abstract partial record with one nested partial record per arm, and its generated `Match` where exhaustiveness matters. `Match` is compiler-checked and a pattern `switch` isn't; a `default: throw new UnreachableException()` shows closure was assumed, not proven. Write the Dunet form so migration is a deletion, not a redesign: arms named as their future case types, no shared state inside the union, no generator-specific conveniences. A native union closes the match and the builder closes the registration, and neither replaces the other.
- Decide implicit conversions per union. Dunet turns them on by default and generates payload-to-union conversions for an arm with one uniquely typed property. Enable them where every arm is a single payload of a distinct type that no caller holds loose, such as an arm over an interface resolved from the container. Disable them where an arm wraps a type used generally elsewhere: a `Snapshot(ContractSnapshot)` arm would silently turn a bare snapshot into that arm. Multi-property arms get no conversion, and one arm reachable implicitly while the rest aren't is worse than none. A native union converts from the case, never from a case's payload, so re-decide this at migration.
- The registration projection (`Case<TCase>(Func<TCase, TUnion> create)`) exists only because the generator's wrapper record must be constructed, and a native union has no wrapper. Don't replace it with reflection or an `Activator` overload in the meantime, which trades a compile-time check for brevity the migration deletes.

### Never do these

- Model a classification as a strategy family: three implementations that each discard a parameter, to choose between values the caller already holds. Why: that is a union modelled as a strategy.
- Use marker-interface arms. A members-less interface matched to decide which variable the caller reads is a bool wearing a type.
- Add a second arm for an identical signature. Why: two arms with the same header are one interface and two implementations.
- Return `Result<T?, TError>`. A nullable success value makes the caller unwrap twice to tell absent from failed; model the absence as a case.
- Match every arm only to read common data. If consumers match only to reach a field every case has, that data is in the wrong place; move it out of the union.

## Check

For a keyed union, check that every arm differs in signature, that no key appears outside the registration block and factory call, and that no arm discards a parameter.
