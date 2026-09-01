# Requests and Handlers (CQRS)

Requests represent a command or a query. Every request needs exactly one handler.

## Defining a Request

A request that returns a value implements `IRequest<TResponse>`:

```csharp
public record CreateProductCommand(string Name, decimal Price) : IRequest<int>;
```

A request that does not return a value implements `IRequest`:

```csharp
public record DeleteProductCommand(int ProductId) : IRequest;
```

## Defining a Handler

Each request needs a class that implements `IRequestHandler<TRequest, TResponse>`:

```csharp
public class CreateProductCommandHandler : IRequestHandler<CreateProductCommand, int>
{
    public async Task<int> Handle(CreateProductCommand request, CancellationToken cancellationToken)
    {
        // Your business logic here (e.g., save to database)
        int generatedId = 42;

        return await Task.FromResult(generatedId);
    }
}
```

Handlers are found and registered automatically when you call `AddMediatron(...)` during startup. See [Dependency Injection Setup](Dependency-Injection).

## Sending a Request

Use `IMediator.SendAsync` to send a request and get the result:

```csharp
var productId = await _mediator.SendAsync<CreateProductCommand, int>(command);
```

## Best Practices

- Keep one handler per request — Mediatron expects a 1-to-1 relationship.
- Use `record` types for requests to keep them simple and immutable.
- Put validation and business rules inside the handler, not the controller.

Next: [Notifications (Pub/Sub)](Notifications)
