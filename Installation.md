# Installation

Install Mediatron in the project that defines your requests, notifications, handlers, and pipeline behaviors.

## .NET CLI

```bash
dotnet add package Mediatron
```

## Package Manager Console

```powershell
Install-Package Mediatron
```

## Requirements

- .NET 8 or later. The package targets `net8.0` and `net10.0`.
- Microsoft.Extensions.DependencyInjection.
- A C# compiler that supports Roslyn incremental source generators. Use a supported .NET SDK for your target framework.

The source generator is included in the NuGet package. You do not need a separate generator package.

If your application has several projects, keep the mediator declarations in one application project. Reference that project from your executable or API project. See [Dependency Injection](Dependency-Injection).

Next: [Getting Started](Getting-Started).
