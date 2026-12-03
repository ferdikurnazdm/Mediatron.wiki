# Core Concepts

## The mediator pattern

A sender gives a message to the mediator. The mediator calls the matching handler. This keeps the sender separate from the code that performs the work.

## Commands and queries

A command usually changes data. A query usually reads data. Both can use either request contract, depending on whether they return a value.

Mediatron supports CQRS-style applications, but does not require a separate read or write database.

## Building blocks

| Contract | Purpose |
|---|---|
| `IBaseRequest` | Common message contract. |
| `IRequest` | Request without a response. |
| `IRequest<TResponse>` | Request with a response. |
| `IRequestHandler<TRequest>` | Handles a request without a response. |
| `IRequestHandler<TRequest, TResponse>` | Handles a request with a response. |
| `INotification` | In-process event. |
| `INotificationHandler<TNotification>` | Reacts to an event. |
| `IPipelineBehavior<TRequest>` | Wraps a request without a response. |
| `IPipelineBehavior<TRequest, TResponse>` | Wraps a request with a response. |
| `IMediator` | Generated interface for sending requests and publishing notifications. |

`IRequest<TResponse>` and `IRequest` are separate contracts. Both derive from `IBaseRequest`.

## Request or notification?

A request must have exactly one matching handler. A notification can have zero, one, or multiple handlers. Notification handlers run sequentially.

## Pipeline behaviors

A behavior wraps a request handler. It can run code before or after the next step, stop execution, or change the response. Behaviors do not wrap notifications.

## Compile time and runtime

At compile time, the generator discovers supported messages and components, validates declarations, and generates mediator methods and DI registrations.

At runtime, the mediator resolves handlers through DI. If pipeline behaviors are enabled, it builds a delegate chain around the request handler.

See [Source Generator](Source-Generator) and [Pipeline Behaviors](Pipeline-Behaviors).
