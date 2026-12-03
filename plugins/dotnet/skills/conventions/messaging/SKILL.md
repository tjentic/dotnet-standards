---
name: messaging
description: Use when publishing integration events through an outbox or writing the processor that pumps a message-broker subscription to its handlers.
---

# Messaging

Owns the integration-event publisher role and the processor that pumps a broker subscription.

Applies to services that publish or consume integration events through a message broker. `domain-events` owns the boundary between domain and integration events and the pre-commit translation, including broker events the same service's own worker consumes. The class that reacts to a message is its `<Event>Handler`.

## Publish through the one generic publisher

Publish through `IIntegrationEventPublisher.PublishAsync<TEvent>`, which stages the event in the outbox and commits with the caller's unit of work. It is the one broker-abstraction role per solution, generic over the event type.

```csharp
public interface IIntegrationEventPublisher
{
    Task PublishAsync<TEvent>(TEvent integrationEvent, CancellationToken ct = default)
        where TEvent : IIntegrationEvent;
}
```

## The processor pumps a subscription, the handler reacts to it

- Name the role that pumps a broker subscription `<Subscription>Processor`, such as `OrderEventsProcessor`: a `BackgroundService` in the infrastructure project that owns one subscription, dispatches each received message to its `<Event>Handler`, then settles it. (`HostedService` names the host mechanism, `Consumer` is the handler's role in some SDKs, `Worker` has no contract, `Listener` and `Subscriber` read as the handler.)
- Give the processor explicit `private readonly` fields assigned with `this.` (no primary-constructor capture), and use the broker SDK's own type (`ServiceBusProcessor` below) as the receive source.
- Dispatch each message to its handler in a fresh DI scope (the processor is a singleton and handlers are scoped). The processor settles the message (complete, abandon or dead-letter) once its handler has run; the handler owns only the business reaction. A handler that throws leaves the message unsettled, so the broker redelivers it and dead-letters it after its maximum delivery count. Register the `ServiceBusProcessor` with `AutoCompleteMessages = false`.

```csharp
internal sealed class OrderEventsProcessor : BackgroundService
{
    private readonly ServiceBusProcessor processor;
    private readonly IServiceScopeFactory serviceScopeFactory;
    private readonly ILogger<OrderEventsProcessor> logger;

    public OrderEventsProcessor(
        ServiceBusProcessor processor,
        IServiceScopeFactory serviceScopeFactory,
        ILogger<OrderEventsProcessor> logger)
    {
        this.processor = processor;
        this.serviceScopeFactory = serviceScopeFactory;
        this.logger = logger;
        processor.ProcessMessageAsync += HandleMessageAsync;
        processor.ProcessErrorAsync += HandleErrorAsync;
    }

    protected override Task ExecuteAsync(CancellationToken stoppingToken) =>
        processor.StartProcessingAsync(stoppingToken);

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        await processor.StopProcessingAsync(cancellationToken).ConfigureAwait(false);
        await base.StopAsync(cancellationToken).ConfigureAwait(false);
    }

    private async Task HandleMessageAsync(ProcessMessageEventArgs args)
    {
        var integrationEvent = args.Message.Body.ToObjectFromJson<OrderPlacedEvent>();

        var scope = serviceScopeFactory.CreateAsyncScope();
        await using (scope.ConfigureAwait(false))
        {
            var handler = scope.ServiceProvider.GetRequiredService<IIntegrationEventHandler<OrderPlacedEvent>>();
            await handler.HandleAsync(integrationEvent, args.CancellationToken).ConfigureAwait(false);
        }

        await args.CompleteMessageAsync(args.Message, args.CancellationToken).ConfigureAwait(false);
    }

    private Task HandleErrorAsync(ProcessErrorEventArgs args)
    {
        logger.SubscriptionProcessingFailed(args.EntityPath, args.Exception);
        return Task.CompletedTask;
    }
}
```

## Check

Check that one processor owns each subscription, each message is handled in a fresh scope and settled by the processor, and auto-complete is off.
