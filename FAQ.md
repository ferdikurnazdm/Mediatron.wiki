# FAQ

### What is Mediatron?

Mediatron is a lightweight mediator library for .NET. It helps you implement the CQRS pattern and Pub/Sub notifications with minimal setup.

### How is Mediatron different from MediatR?

Mediatron aims to be a smaller, simpler alternative. It focuses on the core mediator features: sending requests, publishing notifications and pipeline behaviors, with native support for `Microsoft.Extensions.DependencyInjection` and a compile-time source generator for typed `SendAsync`.

### Do I need a specific .NET version?

The package targets `net8.0` and `net10.0`, so it works with .NET 8 or later. Check the [NuGet package page](https://www.nuget.org/packages/Mediatron) for details.

### Do I need to install the source generator separately?

No. It is bundled in the `Mediatron` package. See [Source Generator](Source-Generator).

### Why doesn't `SendAsync(request)` compile for my request?

The generated method exists only for public, non-generic, non-nested requests that implement `IRequest<TResponse>` and have a publicly accessible response type. Check the diagnostics `MED001`–`MED006` in your build output, or use the explicit `SendAsync<TRequest, TResponse>(request)` call, which always works.

### What changed in version 2.0?

`IRequest<TResponse>` no longer inherits from `IRequest`, and the source generator was added. See the [Changelog](https://github.com/ferdikurnazdm/Mediatron/blob/main/CHANGELOG.md).

### Can one request have more than one handler?

No. Each request (`IRequest` / `IRequest<TResponse>`) must have exactly one handler. With none or several, `SendAsync` throws an `InvalidOperationException`. If you need multiple handlers to react to the same thing, use a **notification** instead. See [Notifications (Pub/Sub)](Notifications).

### Can a notification have zero handlers?

Yes. Publishing a notification with no registered handlers will simply do nothing — it will not throw an error.

### How do I add logging or validation around my handlers?

Use a **Pipeline Behavior**. It wraps your handler so you can run code before and after it, without changing the handler. See [Pipeline Behaviors](Pipeline-Behaviors).

### Where can I report a bug or ask a question?

Please open an issue on the [GitHub Issues page](https://github.com/ferdikurnazdm/Mediatron/issues).

### How can I contribute?

See the [Contributing](https://github.com/ferdikurnazdm/Mediatron/blob/main/CONTRIBUTING.md) page.
