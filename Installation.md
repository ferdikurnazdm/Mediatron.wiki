# Installation

Mediatron is available as a NuGet package. You can add it to your .NET project using the .NET CLI.

## Using the .NET CLI

```bash
dotnet add package Mediatron
```

## Using the Package Manager Console

```powershell
Install-Package Mediatron
```

## Requirements

- .NET 8.0 or later (the package targets `net8.0` and `net10.0`).
- `Microsoft.Extensions.DependencyInjection` (installed automatically as a dependency).

## Source Generator

The source generator is bundled inside the `Mediatron` package as an analyzer. You do **not** need to install anything else, and there is nothing to enable. See [Source Generator](Source-Generator).

Once installed, move on to [Getting Started](Getting-Started) to register Mediatron in your app.
