---
name: keyed-strategies
description: Use when behaviour varies by a closed key such as an enum and every variant shares one interface, resolved through keyed dependency injection.
---

# Keyed strategies

Owns the shape for behaviour that varies by a closed key through keyed dependency injection, when every variant implements one identical interface. It applies to projects that use Microsoft.Extensions.DependencyInjection. Variants whose parameters or return types differ are a union, which `keyed-unions` owns; applying these rules to that shape produces implementations that discard parameters, marker-interface arms, and parameter objects invented to force different shapes into one signature.

Unless a rule names its own source, its source is Tommy's decision, recorded in TJ Agents [`dotnet:keyed-strategies`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/keyed/strategies/SKILL.md). A rule that cites a reference also rests on that decision.

## Agreed

### The factory and the builder

- Declare every strategy family vertically at the owning module's composition root. A module-local generic factory owns keyed resolution, and operation-specific facades delegate through it. Consumers never branch on the key, never see the registration mechanism, and never inject the generic factory only to perform a business operation. The source gives no reason.
- Name the factory for what it returns. The key is only the selection input. The source gives no reason.

```csharp
internal interface IFulfilmentStrategyFactory<TStrategy>
    where TStrategy : class
{
    TStrategy Create(FulfilmentMode mode);
}

internal sealed class FulfilmentStrategyFactory<TStrategy> : IFulfilmentStrategyFactory<TStrategy>
    where TStrategy : class
{
    private readonly IKeyedServiceProvider keyedServiceProvider;

    public FulfilmentStrategyFactory(IKeyedServiceProvider keyedServiceProvider)
    {
        this.keyedServiceProvider = keyedServiceProvider;
    }

    public TStrategy Create(FulfilmentMode mode) =>
        keyedServiceProvider.GetRequiredKeyedService<TStrategy>(mode);
}
```

- Use a builder that records registrations before mutating `IServiceCollection`, then rejects duplicate keys, undeclared or incomplete coverage, unexpected keys and conflicting lifetimes. Every family declares `RequireAll<T>()` or `RequireExactly<T>(...)`. Why: adding an enum member then fails composition until the new type is handled deliberately; the alternative is a `GetRequiredKeyedService` that throws in production for one key nobody remembered.

```csharp
services.AddFulfilmentStrategies(strategies =>
{
    strategies.For(FulfilmentMode.Courier)
        .AddSingleton<IFulfilmentMapper, CourierFulfilmentMapper>()
        .AddSingleton<IFulfilmentUpdater, CourierFulfilmentUpdater>();

    // The other modes follow in the same vertical block.

    strategies.RequireAll<IFulfilmentMapper>();
    strategies.RequireAll<IFulfilmentUpdater>();
});
```

### Rules of the shape

- A factory returns a selected component, and a resolver consumes one and returns the final domain answer. Mappers, renderers, serializers and calculators keep naming the operation they perform; sharing a selection mechanism doesn't turn those suffixes into `Strategy`. The source gives no reason.
- Factories and keys are module-local; a key-generic builder may be shared from a service-internal library. Two modules with different runtime concerns own separate factories and registration blocks. Don't create a cross-module registry or put the factory in a shared contracts package. The source gives no reason.
- Only the factory implementation performs keyed lookup. A composition root may register the scoped keyed-provider adapter; application handlers, steps, services and named facades never inject it or call `GetRequiredKeyedService`. The source gives no reason.
- The factory is scoped. Stateless leaves may stay singleton, but any unkeyed facade that captures the factory must also be scoped. Why: a selected leaf may depend on scoped repositories or clients.
- Named facades remain the business API: they implement their operation-specific interfaces and delegate selection to the module factory. A named factory stays a factory where its caller really needs the selected instance. The source gives no reason.
- One exhaustive match over a sealed hierarchy at one call site is fine. The prohibition is on a branch repeated across key-agnostic components. A module boundary needs a carrier, and matching its arms once where it is received is the boundary working.
- Methods return existing domain types or scalars. Don't mint a one-use DTO, and don't return an enum every caller must reinterpret; add a second operation-specific method when a caller needs another value. The source gives no reason.

### When the container can't reach the branch

- An entity is materialized by the ORM, not the container, so it can neither inject the factory nor be a keyed leaf. There the type hierarchy is the family and the persistence discriminator is the key. Map table-per-hierarchy onto the key column that already exists instead of adding a second one, and let each leaf declare what the branch used to ask for. One leaf per key, each holding only its own fields. Why: each leaf then declares what the branch used to ask for, and there is nowhere left for a switch to live.

```csharp
builder.HasDiscriminator(fulfilment => fulfilment.Mode);

public abstract class Fulfilment
{
    public abstract bool RequiresTracking { get; }
}

public sealed class CourierFulfilment : Fulfilment
{
    public string TrackingNumber { get; private set; } = null!;

    public override bool RequiresTracking => true;
}
```

- A leaf that covers two keys and still has to re-ask the key shows the hierarchy sits at the wrong granularity, which is what the `_ => throw` arm of an inexhaustive switch reports. Columns meaningful for some keys and always null for the rest say the same thing one layer down. Never hoist a leaf's operation onto the base to make one signature fit: a leaf that overrides with a discard parameter performs a different operation, so match once at the call site that owns that calculation.

### Match on capability, not on the key

- Concerns partition a key differently: the values that share a settlement rule are rarely the values that share a financial operation or a cancellation path. Give the shared concern its own interface and match on that. A `bool RequiresX` threaded through constructors is the same branch, hidden, because the leaves that set it are the capability. Add a capability only when a second real consumer needs it, never on the partition table alone. Why: no single inheritance axis serves every partition, which is why one coarse hierarchy leaves each consumer re-splitting by hand.

### Never do these

- Branch on the key inside key-agnostic components. A `mode == Courier ? … : …` in an otherwise agnostic handler, service or mapper plants a business rule where nobody looks and invites copy-paste; the rule lives in exactly one resolver.
- Locate services outside the factory: `IKeyedServiceProvider` or `GetRequiredKeyedService<T>(key)` in a handler, step, service or named facade leaks the dispatch mechanism into business code.
- Keep parallel hand-written maps. A `FrozenDictionary<TKey, …>` per facade duplicates the coverage declaration and lets one family drift when a key is added. A frozen map is right for closed key-to-data tables (see `mapping`).
- Use an enum plus a switch as an API. Return the resolved value, not a label every caller re-interprets. Why: returning a label every caller re-interprets with its own switch multiplies the branch across the codebase.
- Create throwaway result records that only carry one resolver's return values; prefer separate methods or an existing domain type. Why: a record created only to carry one resolver's return values is noise.
- Mirror a family into a downstream module. Where a value must survive later edits to its source, freeze it once on the type that owns the frozen fact and carry it as one payload. Why: copying per-key fields into a second parallel hierarchy duplicates the data instead of dispatching it.
- Write a per-key literal in a base constructor call (`: Base(..., true, ...)` per leaf). It is a switch spelled as many call sites and reaches storage as a column no reader can trust; declare it as an overridden member on the leaf that knows the answer.
- Write discard-tuple calls (`var (thing, _) = await GetPairAsync(...)`); the API is the wrong shape for the caller, so add the single-value method.

## Check

For a change that varies behaviour by key, check that the key appears only in registration and the factory call, that every family declares full coverage, and that no consumer injects the keyed provider.
