---
name: keyed-strategies
description: Use when behaviour varies by a closed key such as an enum and every variant shares one interface, resolved through keyed dependency injection.
---

# Keyed strategies

Owns the shape for behaviour that varies by a closed key through keyed dependency injection, when every variant implements one identical interface.

Applies to projects that use Microsoft.Extensions.DependencyInjection, when every variant implements one identical interface. Variants whose parameters or return types differ are a union, owned by `keyed-unions`; forcing them into this shape yields implementations that discard parameters, marker-interface arms and invented parameter objects.

## The factory and the builder

- Declare every strategy family vertically at the owning module's composition root. A module-local generic factory owns keyed resolution, and operation-specific facades delegate through it. Consumers see neither the key branch nor the registration mechanism, and inject the generic factory only to obtain a selected component, not to perform a business operation.
- Name the factory for what it returns; the key is only the selection input.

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

- Use a builder that records registrations before mutating `IServiceCollection`, then rejects duplicate keys, undeclared or incomplete coverage, unexpected keys and conflicting lifetimes. Every family declares `RequireAll<T>()` or `RequireExactly<T>(...)`, so adding an enum member fails composition until handled, instead of a `GetRequiredKeyedService` throwing in production.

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

## Rules of the shape

- A factory returns a selected component, and a resolver consumes one and returns the final domain answer. Mappers, renderers, serializers and calculators keep naming the operation they perform; sharing a selection mechanism doesn't make them `Strategy`.
- Factories and keys are module-local; a key-generic builder may be shared from a service-internal library. Two modules with different runtime concerns own separate factories and registration blocks, with the factory in the module rather than a cross-module registry or shared contracts package.
- Only the factory implementation performs keyed lookup. A composition root may register the scoped keyed-provider adapter; application handlers, steps, services and named facades receive the factory's selected component instead of the provider.
- The factory is scoped (a selected leaf may depend on scoped repositories or clients). Stateless leaves may stay singleton, and any unkeyed facade that captures the factory is also scoped.
- Named facades remain the business API: they implement their operation-specific interfaces and delegate selection to the module factory. A named factory stays a factory where its caller really needs the selected instance.
- One exhaustive match over a sealed hierarchy at one call site is fine; what to avoid is a branch repeated across key-agnostic components. A module boundary needs a carrier, and matching its arms once where it is received is the boundary working.
- Methods return existing domain types or scalars. Add a second operation-specific method when a caller needs another value, rather than a one-use DTO or an enum every caller reinterprets.

## When the container can't reach the branch

An entity is materialized by the ORM, not the container, so it can neither inject the factory nor be a keyed leaf. There the type hierarchy is the family and the persistence discriminator is the key. Map table-per-hierarchy onto the key column that already exists, with one leaf per key holding only its own fields, and let each leaf declare what the branch used to ask for.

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

A leaf that covers two keys and still re-asks the key shows the hierarchy is at the wrong granularity (the `_ => throw` arm of an inexhaustive switch reports the same), and so do columns meaningful for some keys and always null for the rest. When a leaf's operation needs a different signature, match once at the call site that owns that calculation; a leaf overriding a base operation with a discard parameter performs a different operation.

## Match on capability, not on the key

Concerns partition a key differently: the values that share a settlement rule are rarely the values that share a financial operation or a cancellation path. Give the shared concern its own interface and match on that; a `bool RequiresX` threaded through constructors is the same branch hidden, because the leaves that set it are the capability. Add a capability only when a second real consumer needs it, not on the partition table alone.

## Avoid

- Branching on the key inside key-agnostic components (`mode == Courier ? … : …` in an agnostic handler, service or mapper): the rule lives in exactly one resolver.
- Locating services outside the factory (`IKeyedServiceProvider` or `GetRequiredKeyedService<T>(key)` in business code).
- Parallel hand-written maps: a `FrozenDictionary<TKey, …>` per facade duplicates the coverage declaration. A frozen map suits closed key-to-data tables (see `mapping`).
- An enum plus a switch as an API: return the resolved value, not a label every caller re-interprets with its own switch.
- Throwaway result records that only carry one resolver's return values: use separate methods or an existing domain type.
- Mirroring a family into a downstream module: freeze a value that must survive later source edits once, on the type that owns the frozen fact, and carry it as one payload.
- A per-key literal in a base constructor call (`: Base(..., true, ...)` per leaf): it is a switch spelled as many call sites and reaches storage as an untrustworthy column. Declare it as an overridden member on the leaf that knows the answer.
- Discard-tuple calls (`var (thing, _) = await GetPairAsync(...)`): add the single-value method.

## Check

Check that the key appears only in registration and the factory call, every family declares full coverage, and no consumer injects the keyed provider.
