---
name: dependency-injection
description: Use when registering services with Microsoft.Extensions.DependencyInjection, writing a constructor that takes collaborators, or choosing a service lifetime.
---

# Dependency injection

Owns DI registration shape: interface-typed dependencies, composition roots and dependency-holders. It applies to projects that use Microsoft.Extensions.DependencyInjection. Class names follow `naming`.

## Agreed

### Inject interfaces and register them in the owning composition root

- Inject collaborators as interfaces and register each interface with its implementation. Use a concrete type only where an interface adds no value or makes an established pattern worse. Why: a caller then depends on a contract it can replace. Source: Tommy's decision, TJ Agents [`dotnet:dependency-injection`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/dependency-injection/SKILL.md).
- Register your own services in the owning module's or library's composition-root extension, and use constructor injection. Don't reach for `IServiceProvider` or a factory lambda for an ordinary graph. Why: a lambda that builds a graph by hand is service location wearing a registration's clothes. Source: Tommy's decision, as above.
- For a third-party SDK, use the vendor's own DI extension or root client where one exists; otherwise register only the service types actually consumed. Keep the SDK behind an infrastructure adapter, and never rebuild the vendor's service graph from `IServiceProvider` lambdas. Source: Tommy's decision, as above.
- Resolve by key at runtime in one place only (see `keyed-strategies`). Application handlers, steps, services and named facades never inject a service provider or call `GetRequiredKeyedService`. Source: Tommy's decision, as above.

### Dependency-holders

- A type whose whole job is to surface its injected dependencies as public members of an interface it implements assigns its constructor parameters straight to public get-only auto-properties. Keep the parameters concrete so DI resolves the registered concrete step, and type the properties as the interface consumers see. Why: a private field mirrored by an expression-bodied property is two members and a pointless hop for one dependency. Source: Tommy's decision, as above.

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

- Don't use this to drop `private readonly` fields elsewhere. It applies only where the member is a real public part of the type's contract and passes the dependency straight through. A dependency the type consumes internally stays a `private readonly` field (see `fields`). The assignment stays unqualified because the property name differs from the parameter. Source: Tommy's decision, as above.

### Lifetimes

- A component that resolves other components must not outlive them. A singleton that captures a scoped dependency pins it for the process lifetime, and a facade that captures a scoped resolver must itself be scoped. Where a stateful singleton legitimately captures a typed HTTP client, treat the pinned message handler as a deliberate, documented trade-off, never the default for a hot or DNS-volatile client. Why: a captive dependency outlives the scope that owns it. Source: Microsoft [dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines); Tommy's decision, as above.

## Check

For a new registration or constructor, check that it injects interfaces, registers in the owning root, uses no service locator, and holds no scoped service in a longer-lived one.
