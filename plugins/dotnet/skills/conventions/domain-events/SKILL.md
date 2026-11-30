---
name: domain-events
description: Use when raising a domain event from an entity, writing a domain event handler, or translating a domain event into a published integration event.
---

# Domain events

Owns how a domain event is raised, dispatched at save, and translated into a published integration event. It applies to domain models that raise and dispatch in-process events. Dispatch at the EF Core save boundary is `efcore:event-dispatch`, and the integration-event publisher is `messaging`.

A domain method that changes state never calls a bus, a notifier or another module. It raises a domain event on the entity, and the persistence layer dispatches it when the change is saved. Two things follow: the domain project takes no infrastructure dependency, and a caller can't forget to publish, because publishing is no longer the caller's job.

## Agreed

### An entity composes an event collection

- Have the entity implement a two-member raiser contract (the read-only event list, and a clear) by holding a private collection object and calling `Raise(...)` from its own methods. Use composition, not an aggregate base class. Why: the entity stays free to inherit whatever its persistence layer needs, and a mapped read model that raises nothing doesn't implement the contract. Source: Tommy's decision, TJ Agents [`dotnet:domain-events`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/domain/events/SKILL.md).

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

- Make a domain event a `sealed record` that implements the marker interface, named in the past tense with a `DomainEvent` suffix, in the domain project beside the entity that raises it. Source: Tommy's decision, as above.

### Persistence dispatch

- Persistence dispatches the accumulated events at its selected save boundary, and the persistence adapter owns transaction enlistment and the timing of each phase. A post-save callback alone doesn't prove an enclosing transaction has committed. Why: a handler that acts on an event for a change that later rolls back leaves the system wrong. Source: Tommy's decision, as above.

### A pre-commit handler becomes an integration event

- Translate a domain event into an integration event in a pre-commit handler. The domain event stays in-process and carries the entity. Any event published out of process through the broker is an integration event, including one consumed by the same service's own worker, and it carries a flat payload and implements `IIntegrationEvent`. Use one pre-commit handler per domain event, and let it do nothing else. Why: the process boundary defines an integration event, and a service's own worker needs the same broker contract and atomic outbox guarantee as another service. `IIntegrationEventPublisher` is the one broker-abstraction role per solution (see `messaging`). Source: Tommy's decision, as above.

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

- Because the publisher is a transactional outbox, the publish stages a row on the caller's context, so the state change and the promise to tell the world commit or roll back together. Publishing after the commit instead is the classic lost-message bug. Source: Tommy's decision, as above.
- Never let a domain event leave the process. It is a domain-project type that holds a live entity, and every broker subscriber receives the integration event instead. Source: Tommy's decision, as above.

### Handlers are registered per closed event type

- Register every handler against its closed interface in the owning module's DI extension, because the dispatcher resolves `IDomainEventHandler<TEvent>` for each event's runtime type. A handler registered only as its concrete class is never found, and the failure is silent: the event dispatches to nothing. Zero handlers for an event is valid, and more than one is valid and they run in registration order within their phase. Source: Tommy's decision, as above.

```csharp
services.AddScoped<IDomainEventHandler<OrderCancelledDomainEvent>, OrderCancelledDomainEventHandler>();
```

### Anti-patterns

- Publishing an integration event from an application service or handler in parallel with the write: two independent operations with no shared transaction, so the write commits and the message is lost, or the message goes out for a write that rolled back.
- Injecting a bus, mailer or HTTP client into the domain project so the entity can announce itself, which is the dependency this pattern removes.
- A handler that does business work. A pre-commit handler translates and forwards; one that decides something is a domain rule sitting in infrastructure, where no domain test reaches it.
- Raising from a property setter or a mapper. Events belong to intent-named domain methods, and a setter can't say what happened.

Why: each defeats the reason for raising the event in the domain. Source: Tommy's decision, as above.

## Check

For a new event, check that the entity raises it from an intent-named method, that its handler is registered against the closed interface, that one pre-commit handler translates it, and that no domain event leaves the process.
