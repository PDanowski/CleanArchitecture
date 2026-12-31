# CleanArchitecture Notebook

An ASP.NET Core 10 sample application that demonstrates Clean Architecture, Domain-Driven Design concepts, and repository patterns. The application manages projects, to-do items, and notes using a SQLite database.

The primary solution is [`Notebook/Notebook`](Notebook/Notebook).

## Technology

- .NET 10 / ASP.NET Core
- Entity Framework Core with SQLite
- Autofac dependency injection
- MediatR and domain events
- Ardalis repositories and specifications
- xUnit, Moq, ASP.NET Core TestHost, and Entity Framework Core InMemory
- Swagger/OpenAPI
- Docker

## Repository layout

```text
Notebook/Notebook/
├── src/
│   ├── Notebook.Core/          # Domain model, interfaces, specifications, and domain events
│   ├── Notebook.Infrastructure/# EF Core persistence and external implementations
│   ├── Notebook.SharedKernel/  # Base entity, value object, repository, and dispatcher types
│   └── Notebook.Web/           # ASP.NET Core MVC, Razor Pages, API controllers, and endpoints
├── tests/
│   ├── Notebook.UnitTests/
│   ├── Notebook.IntegrationTests/
│   └── Notebook.FunctionalTests/
├── Directory.Packages.props    # Central NuGet package versions
├── Notebook.sln
└── Dockerfile
```

## Architecture

Dependencies point inward from the web and infrastructure layers to the domain model:

- **Notebook.Core** contains the `Project` aggregate, `ToDoItem`, `Note`, specifications, interfaces, services, and domain events.
- **Notebook.SharedKernel** contains reusable building blocks such as `EntityBase`, `ValueObject`, repository interfaces, and the domain event dispatcher.
- **Notebook.Infrastructure** contains the `AppDbContext`, EF Core mappings, repository implementation, and infrastructure service implementations.
- **Notebook.Web** is the composition root and exposes the application through MVC views, Razor Pages, API controllers, and route-based API endpoints.

`Project` is the aggregate root. It owns its to-do items and notes and publishes domain events when items or notes are added, removed, or completed.

## Prerequisites

- .NET SDK `10.0.104` or a compatible SDK with the `latestMajor` roll-forward policy
- Docker, if running the containerized application

Package versions are managed centrally in [`Notebook/Notebook/Directory.Packages.props`](Notebook/Notebook/Directory.Packages.props).

## Run locally

From the repository root:

```bash
dotnet restore Notebook/Notebook/Notebook.sln
dotnet run --project Notebook/Notebook/src/Notebook.Web/Notebook.Web.csproj
```

The development profile uses `http://localhost:57679/` by default. Swagger UI is available at `/swagger` and the startup-service diagnostics page is available at `/list-services`.

## Configuration

The default development database is SQLite:

```json
"ConnectionStrings": {
  "SqliteConnection": "Data Source=database.sqlite"
}
```

The web project creates the database on startup and seeds initial data. A relative database path is resolved under the application's base directory.

Override configuration with environment variables for deployments. For example:

```bash
ConnectionStrings__SqliteConnection='Data Source=/data/database.sqlite'
JWT__Key='a-long-development-or-deployment-secret'
JWT__Issuer='notebook'
JWT__Audience='notebook'
```

Do not use the default JWT signing key outside local development.

## API

The application exposes both MVC API controllers and route-based API endpoints.

| Area | Route | Operations |
| --- | --- | --- |
| API controller | `/api/Projects` | List and create projects; get or complete project items |
| Project endpoints | `/Projects` | Create and list projects |
| Project endpoints | `/Projects/{ProjectId}` | Get, update, and delete a project |
| Project endpoints | `/Projects/{ProjectId}/IncompleteItems` | Search incomplete items for a project |

Open `/swagger` while the application is running for the complete request and response contract.

## Tests

Run the complete solution test suite:

```bash
dotnet test Notebook/Notebook/Notebook.sln
```

- **Notebook.UnitTests** covers domain aggregates, specifications, handlers, and services.
- **Notebook.IntegrationTests** covers EF Core repository behavior.
- **Notebook.FunctionalTests** covers the running web application and HTTP endpoints.

## Docker

Build and run from the repository root:

```bash
docker build -f Notebook/Notebook/Dockerfile -t notebook-web:local Notebook/Notebook
docker run --rm -p 8080:8080 notebook-web:local
```

The container listens on port `8080` and stores SQLite data at `/data/database.sqlite`. Open `http://localhost:8080/swagger` for API documentation.

## Development notes

- Keep domain rules and aggregate invariants in `Notebook.Core`; do not place them in controllers or endpoints.
- Implement external resources and persistence in `Notebook.Infrastructure` behind interfaces from Core or SharedKernel.
- Keep package versions in `Directory.Packages.props` so projects use one centrally managed set of versions.
- Add unit tests for domain behavior and functional/integration tests for behavior that crosses project boundaries.
