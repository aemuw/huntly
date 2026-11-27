# Huntly

A job application tracker built with **C#, .NET 8, ASP.NET Core, and PostgreSQL**.

Huntly helps users manage job applications, companies, deadlines, interviews, and job-search analytics in one place.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-8.0-512BD4?logo=dotnet)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-auth-000000?logo=jsonwebtokens)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Screenshots

### Dashboard

![Dashboard](screenshots/job-applications.png)

### Analytics

![Analytics](screenshots/analytics-f.png)
![Analytics](screenshots/analytics-s.png)

### Companies

![Companies](screenshots/companies.png)

### Authentication

![Login](screenshots/login.png)
![Register](screenshots/register.png)

### API Documentation

![Swagger](screenshots/swagger.png)

## Features

### Job Applications

- Create, edit, delete, and track job applications.
- Track salary expectations, priority, deadlines, and application status.
- Automatically set `AppliedDate` when an application moves to `Applied`.
- Follow the complete job-search lifecycle:

```text
Watchlist → Preparing → Applied → Phone Screen → Technical → Final
                                                      ↓
                                      Offer → Accepted / Rejected / Ghosted / Withdrawn
```

### Companies and Technologies

- Create and manage companies.
- Store company type, size, website, and LinkedIn URL.
- Associate technologies with companies and job applications.

### Authentication and Security

- User registration and login.
- JWT Bearer authentication.
- Password hashing with BCrypt.
- Protected endpoints for authenticated users.

### Analytics

- Application status distribution.
- Priority breakdown.
- Salary expectations by status.
- Job-search funnel and conversion statistics.

### Web Interface

- Single-page interface built with HTML, CSS, and JavaScript.
- Login and registration forms.
- Application dashboard with filters and inline status updates.
- Company management.
- Dark theme.

## Tech Stack

| Area | Technology |
|---|---|
| Language | C# / .NET 8 |
| API | ASP.NET Core Web API |
| Database | PostgreSQL 16 |
| Data access | Entity Framework Core 8, Code-First migrations |
| Architecture | Clean Architecture, Repository pattern, Domain-Driven Design elements |
| Authentication | JWT Bearer, BCrypt |
| Validation | FluentValidation |
| Testing | xUnit, Moq, WebApplicationFactory, EF Core InMemory |
| Logging | Serilog |
| Containers | Docker, Docker Compose |
| CI | GitHub Actions |
| Web UI | HTML, CSS, JavaScript |

## Architecture

Huntly follows a four-layer Clean Architecture approach:

```text
Huntly.Api
    Controllers, middleware, configuration
        ↓
Huntly.Application
    Services, DTOs, validators, exceptions
        ↓
Huntly.Domain
    Entities, interfaces, enums, business rules
        ↑
Huntly.Infrastructure
    EF Core, repositories, JWT, password hashing
        ↓
PostgreSQL
```

## Project Structure

```text
Huntly/
├── Huntly.Api/             # Controllers, middleware, configuration
├── Huntly.Application/     # Services, DTOs, validators, exceptions
├── Huntly.Domain/          # Entities, interfaces, enums
├── Huntly.Infrastructure/  # EF Core, repositories, authentication
├── Huntly.Tests/           # Unit and integration tests
├── ui/                     # Web interface
├── screenshots/            # Project screenshots
├── Dockerfile
└── docker-compose.yml
```

## Getting Started

### Prerequisites

- Docker Desktop

### Run with Docker

```bash
git clone https://github.com/aemuw/huntly.git
cd huntly
docker-compose up --build
```

The API is available at:

```text
http://localhost:5000
```

Swagger UI:

```text
http://localhost:5000/swagger
```

### Run without Docker

Requirements:

- .NET 8 SDK
- PostgreSQL

Create a local database and update the connection string in `Huntly.Api/appsettings.json`.

Apply migrations:

```bash
dotnet ef database update --project Huntly.Infrastructure --startup-project Huntly.Api
```

Run the API:

```bash
dotnet run --project Huntly.Api
```

## API Overview

| Area | Endpoints |
|---|---|
| Authentication | `POST /api/auth/register`, `POST /api/auth/login` |
| Companies | `GET`, `POST`, `PUT` endpoints under `/api/companies` |
| Job applications | `GET`, `POST`, `PUT`, `DELETE` endpoints under `/api/jobapplications` |

All endpoints except `/api/auth/*` require a JWT Bearer token.

## Testing

Run all tests:

```bash
dotnet test
```

The test project includes unit tests for application services and integration tests for authentication, companies, and job-application endpoints.

## Roadmap

### Completed

- [x] Four-layer Clean Architecture.
- [x] JWT authentication and BCrypt password hashing.
- [x] PostgreSQL, Entity Framework Core, migrations, and repositories.
- [x] Docker and Docker Compose setup.
- [x] FluentValidation and centralised exception handling.
- [x] Unit and integration tests.
- [x] Web UI, analytics dashboard, pagination, and structured logging.
- [x] GitHub Actions CI workflow.

### Planned

- [ ] Interview tracking endpoints and interface.
- [ ] Skills checklist for each job application.
- [ ] More detailed technology tracking for companies.
- [ ] Improve mobile layout for the web interface.
- [ ] Add export or report functionality.
- [ ] Add screenshots or a short demo video for the main workflow.

## License

This project is licensed under the MIT License.
