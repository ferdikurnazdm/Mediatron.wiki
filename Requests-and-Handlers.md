# Requests and Handlers

A request describes an operation. Each request needs exactly one matching handler in the application project.

## Request with a response

```csharp
using Mediatron;

namespace ProductApp;

public sealed record CreateProductCommand(string Name, decimal Price) : IRequest<int>;

internal sealed class CreateProductCommandHandler
    : IRequestHandler<CreateProductCommand, int>
{
    public Task<int> Handle(
        CreateProductCommand request,
        CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();

        return Task.FromResult(42);
    }
}
```

Send it using the generated mediator:

```csharp
int productId = await mediator.SendAsync(new CreateProductCommand("Laptop", 1000m));
```

## Request without a response

```csharp
using Mediatron;

namespace ProductApp;

public sealed record DeleteProductCommand(int ProductId) : IRequest;

internal sealed class DeleteProductCommandHandler : IRequestHandler<DeleteProductCommand>
{
    public Task Handle(DeleteProductCommand request, CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();

        Console.WriteLine($"Deleting product: {request.ProductId}");

        return Task.CompletedTask;
    }
}
```

```csharp
await mediator.SendAsync(new DeleteProductCommand(42));
```

## Other supported request types

Public nested requests and publicly accessible nullable, array, and generic response types are supported. A request itself must be non-generic.

For example, these are valid request declarations when each has a matching handler:

```csharp
public sealed record ProductDto(int Id, string Name);

public sealed record GetProductQuery(int ProductId) : IRequest<ProductDto?>;

public sealed record GetProductNamesQuery : IRequest<List<string?>>;

public static class GetProduct
{
    public sealed record Query(int ProductId) : IRequest<ProductDto?>;
}
```

## Cancellation and exceptions

Every generated `SendAsync()` method accepts an optional cancellation token.

```csharp
using CancellationTokenSource source = new();

source.CancelAfter(TimeSpan.FromSeconds(2));

await mediator.SendAsync(new DeleteProductCommand(42), source.Token);
```

Cancellation is cooperative: pass the token to asynchronous work and check it where needed. The mediator does not automatically undo changes already made by a handler.

Exceptions propagate to the caller unless a pipeline behavior handles them. Missing or multiple discovered handlers cause compile-time errors. Missing or multiple runtime handler registrations cause `InvalidOperationException`.

Next: [Notifications](Notifications).
