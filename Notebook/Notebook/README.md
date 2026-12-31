# Notebook Solution

The `Notebook` solution is an ASP.NET Core 10 application for managing projects, to-do items, and notes.

For the full repository overview, architecture, configuration, API, testing, and Docker documentation, see the [repository root README](../../README.md).

## Quick start

From this directory:

```bash
dotnet restore Notebook.sln
dotnet run --project src/Notebook.Web/Notebook.Web.csproj
dotnet test Notebook.sln
```

The application uses SQLite by default and creates the database during startup.
