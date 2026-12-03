---
name: dependency-injection
description: Use when registering services with Microsoft.Extensions.DependencyInjection, writing a constructor that takes collaborators, or choosing a service lifetime.
---

# Dependency injection

Owns DI registration shape: interface-typed dependencies, composition roots and dependency-holders.

Applies to projects that use Microsoft.Extensions.DependencyInjection. Class names follow `naming`.

## Interfaces in the owning composition root

- Inject collaborators as interfaces and register each interface with its implementation. Use a concrete type only where an interface adds no value or makes an established pattern worse.
- Register your own services in the owning module's or library's composition-root extension, with constructor injection. An ordinary graph needs no `IServiceProvider` or factory lambda.
- For a third-party SDK, use the vendor's own DI extension or root client where one exists; otherwise register only the service types actually consumed. Keep the SDK behind an infrastructure adapter, and rebuild no vendor graph from `IServiceProvider` lambdas.
- Resolve by key at runtime in one place only (see `keyed-strategies`). Application handlers, steps, services and named facades inject no service provider and call no `GetRequiredKeyedService`.

## Dependency-holders

A type whose whole job is to surface its injected dependencies as public members of an interface it implements assigns its constructor parameters straight to public get-only auto-properties. Keep the parameters concrete so DI resolves the registered concrete step, and type the properties as the interface consumers see.

```csharp
internal sealed class StandardFulfilmentFlow : IFulfilmentFlow
{
    public StandardFulfilmentFlow(
        ReserveStockStep reserveStockStep,
        ChargeCardStep chargeCardStep,
        DispatchStep dispatchStep)
    {
        Reserve = reserveStockStep;
        Charge = chargeCardStep;
        Dispatch = dispatchStep;
    }

    public IReserveStep Reserve { get; }
    public IChargeStep Charge { get; }
    public IDispatchStep Dispatch { get; }
}
```

This applies only where the member is a real public part of the type's contract and passes the dependency straight through; a dependency the type consumes internally stays a `private readonly` field (see `fields`). The assignment stays unqualified because the property name differs from the parameter.

## Lifetimes

A component that resolves other components lives no longer than they do: a singleton holds only singleton dependencies, and a facade that captures a scoped resolver is itself scoped. Where a stateful singleton legitimately captures a typed HTTP client, document the pinned message handler as a deliberate trade-off, never the default for a hot or DNS-volatile client.

## Check

Check that a new registration or constructor injects interfaces, registers in the owning root, uses no service locator, and holds no scoped service in a longer-lived one.
