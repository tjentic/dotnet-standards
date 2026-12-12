---
name: dependency-injection
description: Use when writing a C# constructor that takes collaborators, registering services with Microsoft.Extensions.DependencyInjection, choosing a service lifetime, or reviewing any of these.
---

# Dependency injection

Owns DI registration shape: interface-typed dependencies, composition roots and dependency-holders.

Applies to projects that use Microsoft.Extensions.DependencyInjection. Class names follow `naming`.

## Registration

- Inject collaborators as interfaces, each registered with its implementation, unless an interface adds no value or makes an established pattern worse.
- Register your own services with constructor injection in the owning module's or library's composition-root extension, without `IServiceProvider` or factory lambdas for an ordinary graph.
- Register a third-party SDK through the vendor's own DI extension or root client where one exists, otherwise only the service types consumed, without rebuilding its graph in `IServiceProvider` lambdas, and keep it behind an infrastructure adapter.
- Resolve by key at runtime in one place only (see `keyed-strategies`); handlers, steps, services and named facades inject the selected component, never a service provider.

## Dependency-holders

A type whose job is to expose its injected dependencies as members of an interface it implements assigns concrete constructor parameters, so DI resolves the registered concrete steps, to public get-only properties typed as the interface consumers see. Use this only for a real public part of the contract passed straight through; a dependency the type consumes stays a `private readonly` field (see `fields`).

```csharp
internal sealed class StandardFulfilmentFlow : IFulfilmentFlow
{
    public StandardFulfilmentFlow(ReserveStockStep reserveStockStep, ChargeCardStep chargeCardStep)
    {
        Reserve = reserveStockStep;
        Charge = chargeCardStep;
    }

    public IReserveStep Reserve { get; }
    public IChargeStep Charge { get; }
}
```

## Lifetimes

Give a component a lifetime no longer than those it resolves: a singleton holds only singletons, and a facade capturing a scoped resolver is scoped. Where a stateful singleton legitimately captures a typed HTTP client, document the pinned message handler as a deliberate trade-off; keep hot or DNS-volatile clients scoped or transient.

## Check

Check that a new registration or constructor injects interfaces, registers in the owning root, uses no service locator, and holds no scoped service in a longer-lived one.
