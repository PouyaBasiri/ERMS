# ERMS

An evolving enterprise-ready application starter focused on modern .NET backend engineering, clean architecture, and maintainable domain design.

> The project is under active development. The implementation and documentation evolve together.

## Technology Stack

- **Runtime:** .NET 10
- **Language:** C#
- **API:** ASP.NET Core Minimal APIs
- **Application:** CQRS-style command/query abstractions and request pipeline behaviors
- **Persistence:** Entity Framework Core 10
- **Database provider:** PostgreSQL via Npgsql
- **API documentation:** OpenAPI, Swagger UI, and Scalar
- **Testing:** xUnit

## Solution Structure

```text
ERMS/
├── src/
│   ├── ERMS.Api/             # HTTP endpoints, API configuration, exception handling
│   ├── ERMS.Application/     # Use cases, handlers, validation, application behaviors
│   ├── ERMS.Contracts/       # API contracts
│   ├── ERMS.Domain/          # Domain model, value objects, rules, domain events
│   ├── ERMS.Infrastructure/  # EF Core, persistence, repositories, event dispatching
│   └── ERMS.SharedKernel/    # Shared domain abstractions and common primitives
└── tests/
    ├── ERMS.Api.Tests/
    ├── ERMS.Application.Tests/
    ├── ERMS.Domain.Tests/
    └── ERMS.IntegrationTests/
```

## Architectural Focus

- Separation of concerns across API, Application, Domain, Infrastructure, and Shared Kernel
- Domain modeling with entities, aggregate roots, and value objects
- CQRS-style application abstractions for commands and queries
- Validation, logging, performance, and transaction pipeline behaviors
- Domain events and infrastructure-level dispatching
- Repository and Unit of Work abstractions
- Consistent result and error modeling
- Pagination primitives and auditable/soft-delete abstractions

## Current Example Use Cases

The current codebase includes user-oriented operations such as:

- Creating a user
- Retrieving a user
- Validating user input
- Enforcing domain rules such as email uniqueness

## Getting Started

### Prerequisites

- .NET 10 SDK
- PostgreSQL
- Git

### Clone

```bash
git clone https://github.com/PouyaBasiri/ERMS.git
cd ERMS
```

### Configure the Database

Configure the PostgreSQL connection string using the configuration key expected by the Infrastructure registration in your local environment.

Do not commit credentials or production connection strings.

### Build and Test

```bash
dotnet restore
dotnet build
dotnet test
```

### Run the API

```bash
dotnet run --project src/ERMS.Api
```

The API project exposes OpenAPI documentation, Swagger UI, and Scalar API Reference in its development setup.

## Engineering Principles

- Prefer explicit boundaries and low coupling
- Keep business rules in the Domain layer
- Keep use-case orchestration in the Application layer
- Keep persistence and external concerns in Infrastructure
- Make behavior observable and testable
- Evolve the starter kit incrementally with working examples

## Roadmap

This repository is actively evolving. Planned areas include:

- Expanding automated unit and integration test coverage
- Strengthening API versioning and API conventions
- Improving local development and container workflows
- Adding production-oriented CI/CD checks
- Refining persistence and domain-event reliability

## License

No license has been declared yet. Until a license is added, reuse, redistribution, and modification are not granted by default.
