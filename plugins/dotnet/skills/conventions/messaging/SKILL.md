---
name: messaging
description: Use when publishing integration events through an outbox or writing the processor that pumps a message-broker subscription to its handlers.
---

# Messaging

Owns the integration-event publisher role and the processor that pumps a broker subscription. It applies to services that publish or consume integration events through a message broker. `domain-events` owns the boundary between domain events and integration events and the pre-commit translation, including broker events the same service's own worker consumes. The class that reacts to a message is its `<Event>Handler`.

## Agreed

### Publish through the one generic publisher

- Publish through `IIntegrationEventPublisher.PublishAsync<TEvent>`, which stages the event in the outbox and commits with the caller's unit of work. It is the one broker-abstraction role per solution, generic over the event type. Why: the state change and the message then commit or roll back together. Source: Tommy's decision, TJ Agents [`dotnet:messaging`](https://github.com/tj-agents/dotnet/blob/8aadd894a6cfe3820a1582b3abc58cc7356ae189/.agents/dotnet/contract/messaging/SKILL.md).

```csharp
public interface IIntegrationEventPublisher
{
    Task PublishAsync<TEvent>(TEvent integrationEvent, CancellationToken ct = default)
        where TEvent : IIntegrationEvent;
}
```

### The processor pumps a subscription, the handler reacts to it

- Name the role that pumps a broker subscription `<Subscription>Processor`, such as `OrderEventsProcessor`: a `BackgroundService` in the infrastructure project that owns one subscription, dispatches each received message to its `<Event>Handler`, then settles it. Don't name it `HostedService` (it names the host mechanism, not the role), `Consumer` (already the handler's role in some broker SDKs), `Worker` (no contract), or `Listener` or `Subscriber` (both read as the handler). Why: a name should say what the role does and not be mistaken for another. Source: Tommy's decision, as above.
- Give the processor explicit `private readonly` fields assigned with `this.`, never a primary-constructor capture, and use the broker SDK's own type (`ServiceBusProcessor` below) as the receive source rather than inventing a receiver role. Source: Tommy's decision, as above and the `fields` convention.
- Dispatch each message to its handler in a fresh DI scope, because the processor is a singleton and handlers are scoped. Settle the message in the processor, once its handler has run (complete, abandon or dead-letter). The handler owns only the business reaction, never the settlement. A handler that throws leaves the message unsettled, so the broker redelivers it and dead-letters it after its maximum delivery count. Register the `ServiceBusProcessor` with `AutoCompleteMessages = false`. Why: settlement is a transport concern, and an unsettled message is how the broker knows to retry. Source: Microsoft [Service Bus message settlement](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement#settling-receive-operations); Tommy's decision, as above.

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

For a new subscription, check that one processor owns it, that each message is handled in a fresh scope and settled by the processor, and that auto-complete is off.
