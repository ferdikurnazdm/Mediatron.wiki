# Migration Guide: v2.x to v3.0.0

Version 3.0.0 replaces the previous runtime mediator with a source-generated mediator. This is a breaking change.

## 1. Update registration

Before:

```csharp
services.AddMediatron(typeof(Program).Assembly);
```

After:

```csharp
services.AddMediatron();
```

The generator discovers supported components at compile time. Runtime assembly scanning is no longer used.

## 2. Update dispatch calls

Before:

```csharp
int id = await mediator.SendAsync<CreateProductCommand, int>(command);
```

After:

```csharp
int id = await mediator.SendAsync(command);
```

The generated `SendAsync()` and `PublishAsync()` methods are strongly typed instance methods. Remove calls to the old generic runtime dispatch methods. The optional cancellation token remains available.

## 3. Review message and handler declarations

Make requests and notifications public and non-generic. Public nested messages are supported. Each request must have exactly one discoverable handler. Unsupported declarations no longer have a runtime dispatch fallback.

Resolve the compile-time errors listed in [Source Generator](Source-Generator). `MED005` is no longer active.

## 4. Review project references

The generated mediator belongs to the project that defines the messages. Consumers should reference that application project. Do not assume that independent mediator declarations from multiple message-bearing projects are automatically combined.

## 5. Review pipeline behaviors

The existing `IPipelineBehavior` and `RequestHandlerDelegate` contracts remain available. Supported behaviors are discovered and registered automatically. Execution follows DI registration order.

Remove duplicate manual registrations. If no valid behavior is discovered at compile time, manual runtime behavior registrations will not be executed. See [Pipeline Behaviors](Pipeline-Behaviors) for the supported open generic mappings and other details.

## 6. Update tests and verify

Configure the generated strongly typed methods directly when mocking `IMediator`. Rebuild the application, run your tests, and check request, notification, and pipeline execution.

See the [Changelog](https://github.com/ferdikurnazdm/Mediatron/blob/main/CHANGELOG.md) for the release history.
