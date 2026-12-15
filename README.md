# CQRS in ASP.NET Core

[![CI](https://github.com/TrongDatUTC/aspnetcore-cqrs-dispatcher/actions/workflows/ci.yml/badge.svg)](https://github.com/TrongDatUTC/aspnetcore-cqrs-dispatcher/actions/workflows/ci.yml)
![.NET](https://img.shields.io/badge/.NET-6.0-512BD4?logo=dotnet)
![License](https://img.shields.io/badge/license-MIT-green)

A minimal, dependency-free implementation of the **Command Query Responsibility Segregation (CQRS)** pattern in ASP.NET Core. Commands are plain objects, each routed by a dispatcher to exactly one handler resolved from the DI container, with no MediatR and no magic.

## Why

CQRS separates *writes* (commands) from *reads* (queries) so each side can evolve, scale and be optimised independently. This repo shows the smallest useful version of the write side: how a command travels from an HTTP endpoint to its handler.

## Architecture

```mermaid
flowchart LR
    Client -->|POST /api/product| Controller[ProductController]
    Controller -->|Dispatch&lt;TCommand&gt;| Dispatcher[CommandDispatcher]
    Dispatcher -->|resolve from DI| Handler["ICommandHandler&lt;TCommand&gt;"]
    Handler --> Store[(In-memory DbContext)]
```

| Piece | Responsibility |
|---|---|
| `ICommand` | Marker interface for commands |
| `CreateProductCommand`, `RateProductCommand` | Immutable intent: what the caller wants to happen |
| `ICommandHandler<T>` | One handler per command type |
| `CommandDispatcher` | Resolves the matching handler from `IServiceProvider` and invokes it; throws if none is registered |
| `ServiceCollectionExtension` | Registers handlers (transient) and the dispatcher (singleton) |

## Run

Requires the [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0).

```bash
cd CQRSImpl
dotnet run
```

Swagger UI is available at `http://localhost:5073/swagger` in Development, or call the API directly:

```bash
curl -X POST http://localhost:5073/api/product \
  -H "Content-Type: application/json" \
  -d '{"name":"Keyboard","description":"Mechanical","unitPrice":49.9}'
```

## Extending

1. Add a command class implementing `ICommand`.
2. Add a handler implementing `ICommandHandler<YourCommand>`.
3. Register it in `ServiceCollectionExtension.AddTransientCollection`.

## Roadmap

- [ ] Query side with a separate read model
- [ ] Unit tests for the dispatcher
- [ ] Async handlers with `CancellationToken`

## License

[MIT](LICENSE)
