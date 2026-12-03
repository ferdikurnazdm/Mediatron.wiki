# Getting Started

This guide creates a small console application with a request and a handler. The examples in this Wiki use simple product types for illustration, rather than reproducing the full sample application.

## 1. Create a project and install Mediatron

```bash
dotnet new console -n ProductApp -f net8.0
cd ProductApp
dotnet add package Mediatron
```

## 2. Create a request and a handler

Create `CreateProductCommand.cs`:

```csharp
using Mediatron;

namespace ProductApp;

public sealed record CreateProductCommand(string Name, decimal Price) : IRequest<int>;
```

Create `CreateProductCommandHandler.cs`:

```csharp
using Mediatron;

namespace ProductApp;

internal sealed class CreateProductCommandHandler
    : IRequestHandler<CreateProductCommand, int>
{
    public Task<int> Handle(
        CreateProductCommand request,
        CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();

        Console.WriteLine($"Creating product: {request.Name}");

        return Task.FromResult(42);
    }
}
```

A real handler would save the product and return its ID. This example returns a fixed value.

## 3. Register Mediatron and send the request

Replace `Program.cs` with:

```csharp
using Mediatron;
using Microsoft.Extensions.DependencyInjection;
using ProductApp;

ServiceCollection services = new();

_ = services.AddMediatron();

using ServiceProvider serviceProvider = services.BuildServiceProvider(
    new ServiceProviderOptions
    {
        ValidateScopes = true,
        ValidateOnBuild = true
    });

using IServiceScope scope = serviceProvider.CreateScope();

IMediator mediator = scope.ServiceProvider.GetRequiredService<IMediator>();

int productId = await mediator.SendAsync(new CreateProductCommand("Laptop", 1000m));

Console.WriteLine($"Product ID: {productId}");
```

Run the application:

```bash
dotnet run
```

Expected output:

```text
Creating product: Laptop
Product ID: 42
```

The generator creates `IMediator`, `Mediator`, and `AddMediatron()` during compilation. No manual handler registration or generic dispatch arguments are needed.

Next: [Requests and Handlers](Requests-and-Handlers).
