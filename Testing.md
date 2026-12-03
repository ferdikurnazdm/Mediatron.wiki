# Testing

You can test handlers and behaviors directly or test the complete generated mediator through DI.

The examples below use xUnit v3 and FluentAssertions, with the request and handler from [Getting Started](Getting-Started).

## Test a handler directly

```csharp
using FluentAssertions;
using ProductApp;
using Xunit;

public sealed class CreateProductCommandHandlerTests
{
    [Fact]
    public async Task Handle_WithValidCommand_ReturnsProductId()
    {
        // Arrange
        CreateProductCommandHandler handler = new();
        CreateProductCommand command = new("Laptop", 1000m);

        // Act
        int result = await handler.Handle(command, TestContext.Current.CancellationToken);

        // Assert
        _ = result.Should().Be(42);
    }
}
```

If the handler is internal and the test is in another assembly, expose internals to that test assembly using `InternalsVisibleTo`, or use a public handler for the example.

## Test the generated mediator

This test checks registration and dispatch together. It assumes the test project references the application project, which owns the generated mediator.

```csharp
using FluentAssertions;
using Mediatron;
using Microsoft.Extensions.DependencyInjection;
using ProductApp;
using Xunit;

public sealed class MediatorTests
{
    [Fact]
    public async Task SendAsync_WithCreateProductCommand_ReturnsProductId()
    {
        // Arrange
        ServiceCollection services = new();
        _ = services.AddMediatron();

        using ServiceProvider provider = services.BuildServiceProvider();
        using IServiceScope scope = provider.CreateScope();

        IMediator mediator = scope.ServiceProvider.GetRequiredService<IMediator>();
        CreateProductCommand command = new("Laptop", 1000m);

        // Act
        int result = await mediator.SendAsync(command, TestContext.Current.CancellationToken);

        // Assert
        _ = result.Should().Be(42);
    }
}
```

## Substitute IMediator

The generated `IMediator` contains ordinary strongly typed interface methods. If you use NSubstitute, you can configure these methods directly:

```csharp
IMediator mediator = Substitute.For<IMediator>();

_ = mediator.SendAsync(
        Arg.Any<CreateProductCommand>(),
        Arg.Any<CancellationToken>())
    .Returns(Task.FromResult(42));
```

There is no generic runtime overload to configure in v3.0.0. Add the `NSubstitute` using and package to your test project if you use this approach.

## Run Mediatron's own tests

The repository requires the .NET 10 SDK. From the repository root:

```bash
dotnet test
```

The test suite covers request and notification discovery, pipeline execution, generated code, diagnostics, runtime integration, and incremental generation.

Next: [FAQ](FAQ).
