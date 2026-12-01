# Welcome to the Mediatron Wiki

**Mediatron** is a lightweight, high-performance mediator library for .NET. It gives you a simple way to use the **CQRS** (Command Query Responsibility Segregation) pattern and a **Publish/Subscribe** notification system, using modern Dependency Injection. It also ships with a compile-time **source generator** that lets you call `SendAsync(request)` without writing generic arguments.

## Why Mediatron?

- **Zero Bloat** — a small, focused codebase built only for performance and simplicity.
- **CQRS Support** — send commands and queries with strong typing.
- **Pub/Sub Notifications** — broadcast events to many handlers at once.
- **Pipeline Behaviors** — wrap logic like logging or validation around your handlers.
- **Source Generator** — `mediator.SendAsync(request)` with no generic arguments, generated at compile time.
- **Native DI Integration** — works directly with `Microsoft.Extensions.DependencyInjection`.
- **Fully Tested** — unit tests written with xUnit, FluentAssertions, and NSubstitute.
- **XML Documented** — good IntelliSense support while coding.

## Wiki Pages

- [Installation](Installation)
- [Getting Started](Getting-Started)
- [Core Concepts](Core-Concepts)
- [Requests and Handlers (CQRS)](Requests-and-Handlers)
- [Notifications (Pub/Sub)](Notifications)
- [Pipeline Behaviors](Pipeline-Behaviors)
- [Source Generator](Source-Generator)
- [Dependency Injection Setup](Dependency-Injection)
- [Testing](Testing)
- [FAQ](FAQ)
- [Contributing](https://github.com/ferdikurnazdm/Mediatron/blob/main/CONTRIBUTING.md)

## Project Links

- [GitHub Repository](https://github.com/ferdikurnazdm/Mediatron)
- [License (MIT)](https://github.com/ferdikurnazdm/Mediatron/blob/main/LICENSE)
- [Changelog](https://github.com/ferdikurnazdm/Mediatron/blob/main/CHANGELOG.md)
