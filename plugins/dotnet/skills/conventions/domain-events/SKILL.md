---
name: domain-events
description: Use when raising a domain event from an entity, writing a domain event handler, or translating a domain event into a published integration event.
---

# Domain events

Owns how a domain event is raised, dispatched at save, and translated into a published integration event.

Applies to domain models that raise and dispatch in-process events. Dispatch at the EF Core save boundary is `efcore:event-dispatch`, and the integration-event publisher is `messaging`.

A domain method that changes state raises a domain event on the entity, and the persistence layer dispatches it when the change is saved. The domain project takes no infrastructure dependency (no bus, notifier or call to another module), and publishing is not the caller's job.

## An entity composes an event collection

- The entity implements a two-member raiser contract (the read-only event list, and a clear) by holding a private collection object and calling `Raise(...)` from its own methods. Use composition rather than an aggregate base class, so the entity can inherit whatever persistence needs and a mapped read model that raises nothing doesn't implement the contract.

```csharp
public sealed class OrderEntity : IEventRaiser
{
    private readonly EventRaiser events = new();

    public OrderStatus Status { get; private set; }
    public IReadOnlyList<IDomainEvent> DomainEvents => events.DomainEvents;
    public void ClearDomainEvents() => events.Clear();

    public void Cancel(string reason)
    {
        Status = OrderStatus.Cancelled;
        events.Raise(new OrderCancelledDomainEvent(this));
    }
}
```

- A domain event is a `sealed record` implementing the marker interface, named in the past tense with a `DomainEvent` suffix, in the domain project beside the entity that raises it.

## Persistence dispatch

Persistence dispatches the accumulated events at its selected save boundary, and the persistence adapter owns transaction enlistment and the timing of each phase. A post-save callback alone doesn't prove an enclosing transaction has committed.

## A pre-commit handler becomes an integration event

- Translate a domain event into an integration event in a pre-commit handler, one handler per domain event that does only that. The domain event stays in-process and carries the entity. Any event published out of process through the broker is an integration event, including one consumed by the same service's own worker, with a flat payload implementing `IIntegrationEvent`, so a service's own worker gets the same broker contract and atomic outbox guarantee as another service. `IIntegrationEventPublisher` is the one broker-abstraction role per solution (see `messaging`).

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

- The publisher is a transactional outbox: the publish stages a row on the caller's context, so the state change and the promise to tell the world commit or roll back together. Publish before the commit, in that transaction.
- A domain event stays in the process (it is a domain-project type holding a live entity); every broker subscriber receives the integration event.

## Handlers are registered per closed event type

Register every handler against its closed interface in the owning module's DI extension, because the dispatcher resolves `IDomainEventHandler<TEvent>` for each event's runtime type; a handler registered only as its concrete class is silently never found. Zero handlers for an event is valid, and several are valid and run in registration order within their phase.

```csharp
services.AddScoped<IDomainEventHandler<OrderCancelledDomainEvent>, OrderCancelledDomainEventHandler>();
```

## Anti-patterns

- Publishing an integration event from an application service or handler in parallel with the write: with no shared transaction, the write commits and the message is lost, or the message goes out for a write that rolled back.
- Injecting a bus, mailer or HTTP client into the domain project so the entity announces itself.
- A pre-commit handler that does business work; it translates and forwards, and a decision belongs in the domain.
- Raising from a property setter or a mapper; raise from intent-named domain methods.

## Check

Check that the entity raises the event from an intent-named method, its handler is registered against the closed interface, one pre-commit handler translates it, and no domain event leaves the process.
