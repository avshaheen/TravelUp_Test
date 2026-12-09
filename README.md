# TravelUp

An ASP.NET Core MVC app for creating and listing items, built in layers and covered by back-end and browser (Playwright) integration tests.

## Tech stack

- ASP.NET Core MVC (.NET 8)
- Entity Framework Core 8 with PostgreSQL (Npgsql)
- NUnit, FluentAssertions, Moq, EF Core InMemory and `WebApplicationFactory` for back-end tests
- Microsoft Playwright for end-to-end UI tests

## Solution structure

| Project | Purpose |
|---|---|
| `TravelUp` | MVC web app: controllers, view models and Razor views |
| `TravelUp.Domain` | Domain entities (`Item`) |
| `TravelUp.DataAccess` | EF Core `AppDbContext`, migrations and a global soft-delete query filter |
| `TravelUp.IntegrationTests` | Back-end controller tests and Playwright UI tests |

## Features

- List items (`GET /Item`)
- Create an item through a form that posts JSON (`POST /Item/Create`) and returns validation errors as JSON
- Soft delete: items flagged `IsDeleted` are filtered out of every query

## Getting started

Requirements: .NET 8 SDK and PostgreSQL.

1. Set the connection string in `TravelUp/appsettings.Development.json`:

   ```
   Host=localhost;Database=Test;Username=postgres;Password=<your password>
   ```

2. Apply the migrations:

   ```
   dotnet ef database update -p TravelUp.DataAccess -s TravelUp
   ```

3. Run the app:

   ```
   dotnet run --project TravelUp
   ```

   Then open `/Item` in the browser.

## Running the tests

```
dotnet test
```

The back-end tests use the EF Core InMemory provider. The Playwright UI tests expect the app to be running at `http://localhost:5091`, and the Playwright browsers must be installed first (`pwsh bin/Debug/net8.0/playwright.ps1 install` from the test project folder).
