# Notifications

Notifications allow several handlers to react to the same event inside the application.

## Define a notification and handlers

```csharp
using Mediatron;

namespace ProductApp;

public sealed record ProductCreatedEvent(int ProductId, string ProductName) : INotification;

internal sealed class EmailNotificationHandler : INotificationHandler<ProductCreatedEvent>
{
    public Task Handle(ProductCreatedEvent notification, CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();

        Console.WriteLine($"Sending email for product {notification.ProductId}");

        return Task.CompletedTask;
    }
}

internal sealed class StockNotificationHandler : INotificationHandler<ProductCreatedEvent>
{
    public Task Handle(ProductCreatedEvent notification, CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();

        Console.WriteLine($"Updating stock for {notification.ProductName}");

        return Task.CompletedTask;
    }
}
```

The generator discovers and registers both handlers. Publish the notification using the generated mediator:

```csharp
await mediator.PublishAsync(new ProductCreatedEvent(42, "Laptop"));
```

## Publishing from a request handler

A request handler can receive `IMediator` through its constructor and publish an event. For example, replace the handler from [Getting Started](Getting-Started) with:

```csharp
internal sealed class CreateProductCommandHandler(IMediator mediator)
    : IRequestHandler<CreateProductCommand, int>
{
    public async Task<int> Handle(
        CreateProductCommand request,
        CancellationToken cancellationToken)
    {
        int productId = 42;

        await mediator.PublishAsync(
            new ProductCreatedEvent(productId, request.Name),
            cancellationToken);

        return productId;
    }
}
```

## Execution rules

- A notification may have zero, one, or multiple handlers.
- Handlers run one at a time in DI registration order.
- Publishing completes after all handlers complete successfully.
- If a handler throws or observes cancellation by throwing, the exception reaches the caller and the remaining handlers are not executed.
- With no handlers, publishing completes successfully.
- Request pipeline behaviors do not wrap notifications.

Notifications are in-process messages, not a message broker or a durable event queue. Publishing does not provide automatic retries or rollback.

Next: [Pipeline Behaviors](Pipeline-Behaviors).
