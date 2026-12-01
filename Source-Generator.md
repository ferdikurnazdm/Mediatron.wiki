# Source Generator

Mediatron includes a Roslyn incremental source generator (`Mediatron.SourceGenerators`). It is bundled inside the `Mediatron` NuGet package, so there is nothing extra to install or enable.

## What it does

At compile time it finds every request that implements `IRequest<TResponse>` and generates a strongly typed `SendAsync` extension method for it.

Without the generator:

```csharp
int id = await mediator.SendAsync<CreateProductCommand, int>(command);
```

With the generator:

```csharp
int id = await mediator.SendAsync(command);
```

The generated method simply forwards to `SendAsync<TRequest, TResponse>(request, cancellationToken)`. There is no extra reflection, caching or dynamic dispatch at runtime.

## Generated code

For each assembly one static class is generated in the `Mediatron` namespace, named `Generated_<AssemblyName>_MediatorExtensions` (non-alphanumeric characters in the assembly name are escaped). Because each assembly gets its own class, solutions with several projects don't collide, and requests defined in another project work as long as that project is compiled with Mediatron too.

Each method looks like this:

```csharp
public static Task<int> SendAsync(
    this IMediator mediator,
    CreateProductCommand request,
    CancellationToken cancellationToken = default)
    => mediator.SendAsync<CreateProductCommand, int>(request, cancellationToken);
```

To inspect the output, enable generated files in your project:

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)Generated</CompilerGeneratedFilesOutputPath>
</PropertyGroup>
```

## Supported shapes

- Classes, records and structs that are **public**, **non-generic** and **not nested**.
- Response types that are publicly accessible, including nullable, array and complex generic types (e.g. `IRequest<List<ProductDto>?>`).
- Partial request declarations are generated once.

Requests without a response (`IRequest`) need no generation: `SendAsync(request)` already infers its type argument.

## Diagnostics

When a request cannot get a generated `SendAsync`, the generator reports a diagnostic. The request itself still works with the explicit `SendAsync<TRequest, TResponse>` call.

| ID | Severity | Meaning |
| --- | --- | --- |
| `MED001` | Info | Request type is not public. |
| `MED002` | Info | Response type is not publicly accessible. |
| `MED003` | Warning | Request implements multiple `IRequest<TResponse>` interfaces. |
| `MED004` | Info | Request is generic. |
| `MED005` | Info | Request is nested. |
| `MED006` | Warning | Request implements both `IRequest` and `IRequest<TResponse>`. |

## Using it across projects

In a Clean Architecture solution, reference Mediatron from the project that defines the requests (e.g. `Application`) and call `SendAsync(request)` from the consuming project (e.g. a Web API) with `using Mediatron;`. See `sample/Mediatron.Sample.Application` and `sample/Mediatron.Sample` in the repository.

## Mocking generated methods in tests

The generated method forwards to the overload that takes a `CancellationToken`. When you substitute `IMediator`, set up that overload. See [Testing](Testing).

Related pages: [Requests and Handlers (CQRS)](Requests-and-Handlers), [Getting Started](Getting-Started)
