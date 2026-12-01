# Dependency Injection Setup

Mediatron plugs directly into `Microsoft.Extensions.DependencyInjection`, so setup only takes one line.

## Registering Mediatron

Call `AddMediatron` and pass the assembly that contains your handlers. Mediatron scans that assembly and registers every `IRequestHandler`, `INotificationHandler`, and `IPipelineBehavior` it finds — you do not need to register any of them by hand.

```csharp
using Mediatron;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMediatron(typeof(Program).Assembly);

var app = builder.Build();
```

## Registering Handlers from Multiple Assemblies

`AddMediatron` takes a single `Assembly`. If your handlers live in a different project (a common setup in layered applications), pass that assembly's type. If they are spread over several projects, call `AddMediatron` once per assembly:

```csharp
builder.Services.AddMediatron(typeof(Program).Assembly);
builder.Services.AddMediatron(typeof(CreateProductCommandHandler).Assembly);
```

## Lifetimes

`IMediator` and all discovered handlers, notification handlers and behaviors are registered with **scoped** lifetime. They can take any registered service through their constructor (for example `ILogger<T>` or a `DbContext`).

## Using IMediator

Once registered, `IMediator` is available anywhere through constructor injection:

```csharp
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;

    public ProductsController(IMediator mediator)
    {
        _mediator = mediator;
    }
}
```

## Behaviors Are Registered Automatically Too

Any class that implements `IPipelineBehavior<TRequest>` or `IPipelineBehavior<TRequest, TResponse>` in the scanned assembly is registered automatically. This works both for a behavior that applies to **all** requests (an open generic class, like `LoggingBehavior<TRequest, TResponse>`) and a behavior written for **one specific** request (like `CreateProductCommandValidationBehavior`). See [Pipeline Behaviors](Pipeline-Behaviors) for examples.

Next: [Testing](Testing)
