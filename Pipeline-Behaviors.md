# Pipeline Behaviors

A **Pipeline Behavior** lets you run code *before* and *after* a request handler, without changing the handler itself. This is useful for things like logging, timing, and validation.

Think of it as a wrapper (or middleware) around your handler.

## Why Use a Behavior?

Instead of adding logging or validation code inside every handler, you write it once as a behavior. Mediatron then runs it automatically around every matching request.

## The Interfaces

There are two versions, one for requests that return a value and one for requests that don't:

```csharp
// For requests with a response (IRequest<TResponse>)
public interface IPipelineBehavior<in TRequest, TResponse> where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken);
}

// For requests without a response (IRequest)
public interface IPipelineBehavior<in TRequest> where TRequest : IRequest
{
    Task Handle(TRequest request, RequestHandlerDelegate next, CancellationToken cancellationToken);
}
```

The `next` delegate calls the next step in the pipeline. If your behavior does not call `next()`, the handler (or the next behavior) will not run.

## Example: A Logging Behavior

This behavior logs how long a request takes, for any request that returns a value:

```csharp
public class LoggingBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly ILogger<LoggingBehavior<TRequest, TResponse>> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior<TRequest, TResponse>> logger)
    {
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        string requestName = typeof(TRequest).Name;

        Console.WriteLine($"[LoggingBehavior] Starting request: {requestName}");

        var stopwatch = Stopwatch.StartNew();

        var response = await next();

        stopwatch.Stop();

        Console.WriteLine($"[LoggingBehavior] Finished request: {requestName} in {stopwatch.ElapsedMilliseconds}ms");

        return response;
    }
}
```

Because this behavior uses generic types (`TRequest`, `TResponse`), it will run for **every** request in your app.

## Example: A Behavior for One Specific Request (Validation)

You can also write a behavior that only targets one specific request type. This is a common way to add validation:

```csharp
public sealed class CreateProductCommandValidationBehavior
    : IPipelineBehavior<CreateProductCommand, int>
{
    public async Task<int> Handle(
        CreateProductCommand request,
        RequestHandlerDelegate<int> next,
        CancellationToken cancellationToken)
    {
        var validator = new CreateProductCommandValidator(request);
        validator.Validate();

        return await next();
    }
}
```

And the same idea for a request that has no return value:

```csharp
public sealed class DeleteProductIdValidationBehavior
    : IPipelineBehavior<DeleteProductCommand>
{
    public async Task Handle(
        DeleteProductCommand request,
        RequestHandlerDelegate next,
        CancellationToken cancellationToken)
    {
        if (request.ProductId <= 0)
        {
            throw new ArgumentException(
                "Product Id must be greater than zero.",
                nameof(request.ProductId));
        }

        // Continue with the rest of the pipeline and, finally, the handler
        await next();
    }
}
```

> **Note:** Always call `next()` when you want the pipeline (and the real handler) to continue. A behavior that returns without calling `next()` stops the request: the handler will not run.

## Order of Execution

When several behaviors apply to the same request, they run in registration order. The first registered behavior is the outermost one: it runs first before the handler and last after it.

## Registering Behaviors

You do not need to register behaviors one by one. `AddMediatron(...)` scans your assembly and registers every class that implements `IPipelineBehavior<>` automatically, the same way it registers your request and notification handlers:

```csharp
services.AddMediatron(typeof(Program).Assembly);
```

Both open generic behaviors (like `LoggingBehavior<TRequest, TResponse>`, which applies to all requests) and behaviors targeting one specific request (like `CreateProductCommandValidationBehavior`) are supported.

## When to Use a Behavior

| Use a Behavior when... |
|---|
| You want the same logic to run before/after many (or all) handlers, e.g., logging, timing, or caching. |
| You want to validate a request before its handler runs. |
| You want to keep cross-cutting logic out of your handlers. |

Related pages: [Requests and Handlers (CQRS)](Requests-and-Handlers), [Dependency Injection Setup](Dependency-Injection)
