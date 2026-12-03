# DogHouse

A REST API for managing a dog house: list, sort and page dogs, and add or edit them.

## Tech stack

- **Backend:** ASP.NET Core 6 Web API, Entity Framework Core, MS SQL Server, Swagger, AspNetCoreRateLimit
- **Testing:** xUnit, Moq, FakeItEasy, FluentAssertions

## Architecture

- `DogHouse` – API controllers and configuration
- `DogHouse.Service` – business logic
- `DogHouse.DAL` – data access with EF Core
- `DogHouse.Domain` – entities and models
- `DogHouse.Tests` – unit tests

## Features

- `GET /ping` health check
- `GET /dogs` with sorting and pagination
- `POST /dogs/dog` to add a new dog or edit an existing one
- Rate limiting to protect the API from too many requests

## Run locally

1. Set the connection string in `DogHouse/appsettings.json`
2. Apply migrations: `dotnet ef database update`
3. Run: `dotnet run --project DogHouse`
4. Open Swagger at `/swagger`
