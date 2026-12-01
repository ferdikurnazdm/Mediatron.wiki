# Getting Started

This page shows the basic steps to start using Mediatron in your project.

## 1. Register Mediatron in Dependency Injection

Mediatron can scan your assembly and register all your handlers, notification handlers and pipeline behaviors automatically.

```csharp
using Mediatron;

var builder = WebApplication.CreateBuilder(args);

// Register Mediatron and scan the current assembly for handlers
builder.Services.AddMediatron(typeof(Program).Assembly);

var app = builder.Build();
```

## 2. Create a Request and a Handler

A "request" is a command or a query. Each request needs a handler that contains the logic.

```csharp
using Mediatron;

// 1. Define the Command/Query
public record CreateProductCommand(string Name, decimal Price) : IRequest<int>;

// 2. Define the Handler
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

## 3. Send the Request

Inject `IMediator` into your controller or service, then send the request.

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;

    public ProductsController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateProductCommand command)
    {
        // Generic arguments are inferred by the source generator
        var productId = await _mediator.SendAsync(command);
        return Ok(new { ProductId = productId });
    }
}
```

The explicit form is always available too:

```csharp
var productId = await _mediator.SendAsync<CreateProductCommand, int>(command);
```

See [Source Generator](Source-Generator) for how `SendAsync(command)` works.

That's it! Your first command is now working end-to-end.

Next, read [Requests and Handlers (CQRS)](Requests-and-Handlers) and [Notifications (Pub/Sub)](Notifications) to learn more.
