# FAQ

## What is Mediatron?

A lightweight, strongly typed, source-generated mediator for .NET. It supports requests, notifications, and pipeline behaviors.

## Do I need another package for source generation?

No. The generator is included in the Mediatron NuGet package.

## Why is AddMediatron() or IMediator missing?

Check that the application project references Mediatron, contains at least one valid request with a matching handler or a valid notification, and builds successfully. Check generator diagnostics. A project containing only behaviors does not generate a mediator.

## Why does SendAsync() or PublishAsync() not compile?

Check that your message is public and non-generic, and that the request has exactly one matching handler. Response types must also be publicly accessible. See [Source Generator](Source-Generator) for the diagnostic list.

## Can I use a mediator across projects?

Yes. Generate it in one application project and reference that project from the consumer. Separate generated mediators are not automatically combined. See [Dependency Injection](Dependency-Injection).

## Can a notification have zero handlers?

Yes. Publishing completes successfully without calling any handlers.

## Do notification handlers run in parallel?

No. They run sequentially in DI registration order.

## Why is my manually registered behavior not running?

If no valid behavior was discovered at compile time, generated requests use direct handler dispatch. See [Pipeline Behaviors](Pipeline-Behaviors).

## Can I control behavior order with an attribute?

Not in v3.0.0. The generated registration order is deterministic, and execution follows DI registration order.

## Does cancellation undo a database change?

No. Cancellation is cooperative and does not automatically roll back side effects. Use appropriate transaction handling in your application.

## What changed in v3.0.0?

The mediator and its registration method are now generated at compile time. See the [Migration Guide](Migration-Guide).

## Where can I report an issue?

Use [GitHub Issues](https://github.com/ferdikurnazdm/Mediatron/issues). See the [contribution guide](https://github.com/ferdikurnazdm/Mediatron/blob/main/CONTRIBUTING.md) for contribution instructions.
