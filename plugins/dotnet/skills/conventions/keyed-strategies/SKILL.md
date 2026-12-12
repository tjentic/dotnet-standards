---
name: keyed-strategies
description: Use when writing, reviewing or deciding C# behaviour that varies by a closed key such as an enum, with every variant behind one interface resolved through keyed dependency injection.
---

# Keyed strategies

Owns the shape for behaviour that varies by a closed key through keyed dependency injection, when every variant implements one identical interface.

Applies to projects that use Microsoft.Extensions.DependencyInjection. Variants whose parameters or return types differ are a union, owned by `keyed-unions`.

## Factory and builder

- Declare each strategy family vertically at the owning module's composition root. A module-local generic factory owns keyed resolution, and operation-specific facades delegate through it. Consumers see neither the key branch nor the registration, and inject the factory only to obtain a selected component, not to perform a business operation.
- Name the factory for what it returns.

```csharp
internal interface IFulfilmentStrategyFactory<TStrategy> where TStrategy : class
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

- Register through a builder that records registrations before mutating `IServiceCollection` and rejects duplicate keys, undeclared or incomplete coverage, unexpected keys and conflicting lifetimes. Every family declares `RequireAll<T>()` or `RequireExactly<T>(...)`, so a new enum member fails composition instead of `GetRequiredKeyedService` throwing in production.

```csharp
services.AddFulfilmentStrategies(strategies =>
{
    strategies.For(FulfilmentMode.Courier)
        .AddSingleton<IFulfilmentMapper, CourierFulfilmentMapper>()
        .AddSingleton<IFulfilmentUpdater, CourierFulfilmentUpdater>();
    strategies.RequireAll<IFulfilmentMapper>();
    strategies.RequireAll<IFulfilmentUpdater>();
});
```

## Rules

- A factory returns a selected component; a resolver consumes one and returns the final domain answer. Name mappers, renderers, serializers and calculators for their operation, not `Strategy`.
- Keep factories and keys module-local. A key-generic builder may be shared from a service-internal library. Modules with different runtime concerns own separate factories and registration blocks, each factory in its module, not in a cross-module registry or shared contracts package.
- Only the factory implementation performs keyed lookup. A composition root may register the scoped keyed-provider adapter; handlers, steps, services and facades receive the selected component.
- Make the factory scoped, since a leaf may depend on scoped repositories or clients, and any unkeyed facade that captures it scoped too. Stateless leaves may stay singleton.
- Named facades are the business API: they implement operation-specific interfaces and delegate selection to the module factory. Keep a named factory where its caller needs the selected instance.
- Put each key rule in exactly one resolver; key-agnostic handlers, services and mappers never branch on the key. One exhaustive match over a sealed hierarchy at one call site is fine, as is matching a boundary carrier's arms once where it is received.
- Return existing domain types or scalars. When a caller needs another value, add an operation-specific method; a one-use result record, an enum each caller switches on, or a tuple the caller half-discards (`var (thing, _) = …`) is a missing method.
- Declare coverage once, in the builder. A frozen map suits a closed key-to-data table (see `mapping`), not a facade's copy of a family.
- Freeze a value that must survive later source edits once, on the type that owns the frozen fact, and carry it as one payload instead of mirroring the family into a downstream module.

## When the container can't reach the branch

An ORM-materialized entity can neither inject the factory nor be a keyed leaf, so its type hierarchy is the family and its persistence discriminator the key. Map table-per-hierarchy onto the existing key column, one leaf per key holding only its own fields. Each leaf declares what the branch used to ask for as an overridden member, not as a per-key literal passed to a base constructor.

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

Regrain the hierarchy when a leaf covering two keys re-asks the key, a switch over it needs a `_ => throw` arm, or columns are meaningful for some keys and always null for the rest. When a leaf's operation needs a different signature, match once at the call site that owns that calculation instead of overriding with a discard parameter.

## Match on capability, not on the key

Concerns partition a key differently. Give each shared concern its own interface and match on that, not on the key or a `bool RequiresX` threaded through constructors. Add a capability only when a second real consumer needs it.

## Check

Check that the key appears only in registration and the factory call, every family declares full coverage, and no consumer injects the keyed provider.
