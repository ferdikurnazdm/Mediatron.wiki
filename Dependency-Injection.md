# Dependency Injection

Mediatron integrates with `Microsoft.Extensions.DependencyInjection`. Its registrations are generated at compile time.

## Register Mediatron

```csharp
using Mediatron;
using Microsoft.Extensions.DependencyInjection;

ServiceCollection services = new();

_ = services.AddMediatron();
```

For ASP.NET Core, use `builder.Services.AddMediatron()` during startup.

The generated method registers the mediator, supported request handlers, notification handlers, and pipeline behaviors. It does not scan assemblies at runtime.

Register any other application services used by your constructors separately.

## Lifetimes

The generated mediator, handlers, and behaviors use scoped lifetime. In ASP.NET Core, use the normal request scope. In console apps and background services, create a scope explicitly.

```csharp
using ServiceProvider serviceProvider = services.BuildServiceProvider(
    new ServiceProviderOptions
    {
        ValidateScopes = true,
        ValidateOnBuild = true
    });

using IServiceScope scope = serviceProvider.CreateScope();

IMediator mediator = scope.ServiceProvider.GetRequiredService<IMediator>();
```

## Constructor injection

Handlers and behaviors can receive registered application services through their constructors. Consumers can receive the generated `IMediator` in the same way.

```csharp
public sealed class ProductService(IMediator mediator)
{
    public Task<int> CreateAsync(string name, decimal price, CancellationToken cancellationToken)
    {
        return mediator.SendAsync(new CreateProductCommand(name, price), cancellationToken);
    }
}
```

## Using multiple projects

Use one application project to define the messages, handlers, and behaviors. Reference Mediatron in that project and reference the application project from your console app or Web API. The consuming project uses the generated mediator and calls its generated registration method.

Do not generate independent `Mediatron.IMediator`, `Mediator`, and `ServiceCollectionExtensions` types in several referenced message-bearing projects and expect them to combine into a single mediator. Cross-project consumption of one generated mediator is supported; automatic aggregation of multiple generated mediators is not.

## Manual registrations

Avoid registering discovered components a second time. Duplicate request handler registrations cause a runtime error. Extra notification handlers can run, and extra behaviors can run when pipeline execution is enabled. Microsoft DI determines their runtime ordering.

For the compile-time pipeline activation limitation, see [Pipeline Behaviors](Pipeline-Behaviors).
