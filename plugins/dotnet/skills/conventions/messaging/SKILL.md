---
name: messaging
description: Use when publishing integration events through an outbox, writing an integration event handler or the processor that pumps a message-broker subscription to its handlers, or reviewing any of these.
---

# Messaging

Owns the integration-event publisher role and the processor that pumps a broker subscription.

Applies to services that publish or consume integration events through a message broker. `domain-events` owns the domain-to-integration translation, including events the same service's own worker consumes. The class that reacts to a message is its `<Event>Handler`.

## Publishing

Publish through `IIntegrationEventPublisher.PublishAsync<TEvent>`, the one broker-abstraction role per solution, which stages the event in the outbox to commit with the caller's unit of work.

```csharp
public interface IIntegrationEventPublisher
{
    Task PublishAsync<TEvent>(TEvent integrationEvent, CancellationToken ct = default)
        where TEvent : IIntegrationEvent;
}
```

## Processing

- Pump each broker subscription with one `<Subscription>Processor`, such as `OrderEventsProcessor`: a `BackgroundService` in the infrastructure project that dispatches each message to its `<Event>Handler`, then settles it. Use `Processor`, not `HostedService`, `Consumer`, `Worker`, `Listener` or `Subscriber`.
- Give the processor explicit `private readonly` fields assigned with `this.`, and receive through the broker SDK's own type, such as `ServiceBusProcessor`.
- Dispatch each message in a fresh DI scope, since the processor is a singleton and handlers are scoped. The handler owns only the business reaction; the processor completes, abandons or dead-letters the message after it runs. A handler that throws leaves the message unsettled for the broker to redeliver and dead-letter after its maximum delivery count. Register the `ServiceBusProcessor` with `AutoCompleteMessages = false`.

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

Check that one processor owns each subscription, each message is handled in a fresh scope and settled by the processor, and auto-complete is off. Check that each handler is named `<Event>Handler` and holds only the business reaction.
