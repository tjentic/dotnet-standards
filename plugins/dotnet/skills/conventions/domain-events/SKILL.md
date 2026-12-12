---
name: domain-events
description: Use when raising a domain event from a C# entity, writing a domain event handler, translating a domain event into a published integration event, or reviewing any of these.
---

# Domain events

Owns how a domain event is raised, dispatched at save, and translated into a published integration event.

Applies to domain models that raise and dispatch in-process events. Dispatch at the EF Core save boundary is `efcore:event-dispatch`; the integration-event publisher is `messaging`.

## Raising

- A domain method that changes state raises a domain event on the entity; persistence dispatches it at save. Raise only from intent-named domain methods, not setters or mappers. The domain project takes no infrastructure dependency (bus, mailer, HTTP client, other module), and the caller doesn't publish.
- The entity implements the two-member raiser contract (read-only event list, clear) by composing a private collection and calling `Raise(...)`, not by inheriting an aggregate base, so it can inherit what persistence needs and a read model that raises nothing skips the contract.

```csharp
public sealed class OrderEntity : IEventRaiser
{
    private readonly EventRaiser events = new();

    public IReadOnlyList<IDomainEvent> DomainEvents => events.DomainEvents;
    public void ClearDomainEvents() => events.Clear();

    public void Cancel(string reason)
    {
        Status = OrderStatus.Cancelled;
        events.Raise(new OrderCancelledDomainEvent(this));
    }
}
```

- A domain event is a `sealed record` implementing the marker interface, named in the past tense with a `DomainEvent` suffix, beside its entity in the domain project.
- Persistence dispatches the accumulated events at its selected save boundary and owns transaction enlistment and the timing of each phase. A post-save callback alone doesn't prove an enclosing transaction committed.

## Translating to an integration event

- Translate each domain event in its own pre-commit handler that only translates and forwards; decisions belong in the domain. The domain event carries the live entity and stays in-process.
- Anything published through the broker is an integration event with a flat payload implementing `IIntegrationEvent`, including one consumed by the same service's own worker. `IIntegrationEventPublisher` is the one broker-abstraction role per solution (see `messaging`).
- The publisher is a transactional outbox staging a row on the caller's context: publish before the commit, in its transaction, so the state change and the message commit or roll back together.

```csharp
public sealed record OrderCancelledDomainEvent(OrderEntity Order) : IDomainEvent;

internal sealed class OrderCancelledDomainEventHandler : IPreCommitDomainEventHandler<OrderCancelledDomainEvent>
{
    private readonly IIntegrationEventPublisher integrationEventPublisher;

    public OrderCancelledDomainEventHandler(IIntegrationEventPublisher integrationEventPublisher)
    {
        this.integrationEventPublisher = integrationEventPublisher;
    }

    public Task HandleAsync(OrderCancelledDomainEvent e, CancellationToken ct = default) =>
        integrationEventPublisher.PublishAsync(new OrderCancelledEvent(e.Order.Id, e.Order.CustomerId, e.Order.CancelledAt), ct);
}

public sealed record OrderCancelledEvent(Guid Id, Guid CustomerId, DateTimeOffset CancelledAt) : IIntegrationEvent;
```

## Registration

Register every handler against its closed interface in the owning module's DI extension; the dispatcher resolves `IDomainEventHandler<TEvent>` by runtime type and never finds one registered only as its concrete class. An event may have zero handlers or several, which run in registration order within their phase.

```csharp
services.AddScoped<IDomainEventHandler<OrderCancelledDomainEvent>, OrderCancelledDomainEventHandler>();
```

## Check

Check that the entity raises the event from an intent-named method, its handler is registered against the closed interface, one pre-commit handler translates it, and no domain event leaves the process.
