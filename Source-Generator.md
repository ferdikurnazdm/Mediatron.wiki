# Source Generator

Mediatron includes a Roslyn incremental source generator in the main NuGet package.

## What is generated?

When the application contains valid messages, the generator creates:

- A public partial `Mediatron.IMediator` interface and a sealed partial `Mediatron.Mediator` implementation.
- Strongly typed `SendAsync()` methods for valid requests.
- Strongly typed `PublishAsync()` methods for valid notifications.
- `ServiceCollectionExtensions.AddMediatron()` for automatic DI registration.

Unlike v2, dispatch methods are instance methods, not extension methods forwarding to a generic runtime mediator.

A simplified generated request method looks like this:

```csharp
public Task<int> SendAsync(
    CreateProductCommand request,
    CancellationToken cancellationToken = default)
{
    IRequestHandler<CreateProductCommand, int> handler =
        ResolveHandler<IRequestHandler<CreateProductCommand, int>>();

    return handler.Handle(request, cancellationToken);
}
```

When valid pipeline behaviors exist, the return statement calls `PipelineExecutor.ExecuteAsync()` instead. The executor resolves matching behaviors through DI at runtime. Discovery and registration code generation happen at compile time, not pipeline execution.

## Supported declarations

- Public, concrete, non-generic request and notification classes, records, and non-ref-like structs.
- Public nested messages with publicly accessible containing types.
- Publicly accessible response types, including nullable, array, and generic response types.
- Accessible concrete handler classes, including internal and nested classes. Open generic request and notification handlers are not supported.
- Accessible concrete closed and supported open generic behavior classes.
- Partial declarations are discovered once. File-local message and implementation types are not supported for automatic generation or registration.

For open generic behaviors, the implementation generic parameters must match the service parameters in number and order. Partially closed or reordered generic mappings and behaviors inside generic containing types are not supported.

## Diagnostics

All active Mediatron diagnostics below are errors in v3.0.0.

| ID | Meaning |
|---|---|
| `MED001` | Request type is not publicly accessible. |
| `MED002` | Response type is not publicly accessible. |
| `MED003` | Request implements multiple response request interfaces. |
| `MED004` | Generic request is not supported. |
| `MED006` | Request implements both `IRequest` and `IRequest<TResponse>`. |
| `MED007` | No matching request handler was discovered. |
| `MED008` | Multiple matching request handlers were discovered. |
| `MED009` | Notification type is not publicly accessible. |
| `MED010` | Generic notification is not supported. |
| `MED011` | Pipeline behavior is not accessible from generated code. |
| `MED012` | Open generic pipeline behavior cannot be registered for its service type. |

`MED005` was removed because public nested requests are now supported. There is no generic runtime dispatch fallback for unsupported messages.

## Viewing generated code

In Visual Studio, expand **Dependencies > Analyzers > Mediatron.SourceGenerators > MediatorGenerator** in the application project.

Generated source files use compact, deterministic names such as `Mediator.Request.CreateProductCommand.<hash>.g.cs` and `Mediator.Notification.ProductCreatedEvent.<hash>.g.cs`. The hash is based on the full type name.

If you need physical generated files for debugging, you can temporarily add this to the project file:

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)Generated</CompilerGeneratedFilesOutputPath>
</PropertyGroup>
```

This is optional. Do not add generated files to your normal source code or commit them.

## Incremental generation

Request, notification, and behavior discovery use separate incremental pipelines. The generator reuses unchanged results where possible. Request source generation depends on whether any valid behavior exists, rather than on the full behavior registration list.

See [Dependency Injection](Dependency-Injection) for multi-project usage.
