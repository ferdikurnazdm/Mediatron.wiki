# Pipeline Behaviors

Pipeline behaviors let you run shared logic around request handlers. Common examples are logging, validation, timing, and caching.

## Contracts

| Request | Behavior | Continuation |
|---|---|---|
| `IRequest` | `IPipelineBehavior<TRequest>` | `RequestHandlerDelegate` |
| `IRequest<TResponse>` | `IPipelineBehavior<TRequest, TResponse>` | `RequestHandlerDelegate<TResponse>` |

Call `next()` to continue to the next behavior or handler.

## Open generic behavior: logging

This example applies to compatible requests that return a response.

```csharp
using Mediatron;

namespace ProductApp;

internal sealed class LoggingBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        Console.WriteLine($"Starting {typeof(TRequest).Name}");

        try
        {
            return await next();
        }
        finally
        {
            Console.WriteLine($"Finished {typeof(TRequest).Name}");
        }
    }
}
```

## Open generic behavior: performance counter

This example applies to requests without a response.

```csharp
using System.Diagnostics;
using Mediatron;

namespace ProductApp;

internal sealed class PerformanceCounterBehavior<TRequest> : IPipelineBehavior<TRequest>
    where TRequest : IRequest
{
    public async Task Handle(
        TRequest request,
        RequestHandlerDelegate next,
        CancellationToken cancellationToken)
    {
        long startTimestamp = Stopwatch.GetTimestamp();

        try
        {
            await next();
        }
        finally
        {
            TimeSpan elapsed = Stopwatch.GetElapsedTime(startTimestamp);

            Console.WriteLine($"{typeof(TRequest).Name} took {elapsed.TotalMilliseconds:F3} ms.");
        }
    }
}
```

The `finally` block runs when the next step completes or throws, including cancellation. The measured time includes the inner pipeline steps.

## Closed generic behavior: validation

This behavior applies only to `CreateProductCommand` from [Getting Started](Getting-Started).

```csharp
using Mediatron;

namespace ProductApp;

internal sealed class CreateProductCommandValidationBehavior
    : IPipelineBehavior<CreateProductCommand, int>
{
    public Task<int> Handle(
        CreateProductCommand request,
        RequestHandlerDelegate<int> next,
        CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();

        ArgumentException.ThrowIfNullOrWhiteSpace(request.Name);

        if (request.Price <= 0)
        {
            throw new ArgumentOutOfRangeException(nameof(request.Price));
        }

        return next();
    }
}
```

If validation fails, `next()` is not called and the handler does not run.

## Registration and execution order

Use `services.AddMediatron()`. Supported behaviors are discovered during compilation and registered as scoped services. Open generic behaviors can use extra generic constraints; incompatible constraints are skipped by Microsoft DI when resolving the behavior collection.

Generated registrations are sorted by service type name and then implementation type name, using ordinal string comparison. The executor follows the actual DI registration order. The first registered matching behavior is the outermost one.

```text
First behavior: before
  Second behavior: before
    Handler
  Second behavior: after
First behavior: after
```

There is no custom order attribute in v3.0.0. Do not assume that a behavior called Validation always runs before a behavior called Transaction.

## Short-circuiting and responses

A behavior may return a response without calling `next()`, for example on a cache hit. It may also change the response returned by `next()`.

Calling `next()` several times runs the remaining chain several times. Use this carefully: a handler may have side effects. Mediatron does not retry automatically.

## Important limitation

If no valid behavior is discovered in the application project at compile time, generated request methods call handlers directly. Behaviors registered manually at runtime will not run in that configuration.

If at least one valid behavior is discovered, all generated request methods use `PipelineExecutor`. DI selects the matching behaviors for each request. A request with no matching behaviors still executes its handler.

The mediator resolves the request handler before entering the pipeline. Short-circuiting skips its `Handle()` method, not necessarily its construction.

See [Dependency Injection](Dependency-Injection) and [Source Generator](Source-Generator).
