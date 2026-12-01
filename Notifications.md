# Notifications (Pub/Sub)

Notifications let you broadcast an event to multiple handlers. This is useful when one action should trigger several side effects.

## Defining a Notification

```csharp
public record ProductCreatedEvent(int ProductId, string ProductName) : INotification;
```

## Defining Handlers

You can create as many handlers as you need for the same notification. All of them will run when the notification is published.

```csharp
// Handler A - Send Email
public class EmailNotificationHandler : INotificationHandler<ProductCreatedEvent>
{
    public async Task Handle(ProductCreatedEvent notification, CancellationToken cancellationToken)
    {
        // Send email logic...
        await Task.CompletedTask;
    }
}

// Handler B - Write a log entry (example of a second handler)
public class LoggingNotificationHandler : INotificationHandler<ProductCreatedEvent>
{
    public async Task Handle(ProductCreatedEvent notification, CancellationToken cancellationToken)
    {
        // Logging logic...
        await Task.CompletedTask;
    }
}
```

## Publishing a Notification

```csharp
await _mediator.PublishAsync(new ProductCreatedEvent(42, "Laptop"));
```

Both `EmailNotificationHandler` and `LoggingNotificationHandler` will run automatically, one after another. If a handler throws, the exception propagates to the caller of `PublishAsync`.

Publishing a notification that has no handlers does nothing and does not throw.

## When to Use Notifications vs Requests

| Use a Request when... | Use a Notification when... |
|---|---|
| You need a single, direct answer. | You want to inform many parts of the app about something that happened. |
| Only one handler should run. | Zero, one, or many handlers can react. |
| Example: `CreateProductCommand` | Example: `ProductCreatedEvent` |

Next: [Dependency Injection Setup](Dependency-Injection)
