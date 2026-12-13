# Clean Architecture Full-Stack Starter: .NET, Angular, and PostgreSQL
> Clean Architecture with RBAC implementation for API (.Net) and UI (Angular)
<p align="center">
  <a href="https://github.com/nitin27may/clean-architecture-docker-dotnet-angular/actions/workflows/angular-build.yml">
    <img src="https://github.com/nitin27may/clean-architecture-docker-dotnet-angular/actions/workflows/angular-build.yml/badge.svg" alt="Angular Build">
  </a>
  <a href="https://github.com/nitin27may/clean-architecture-docker-dotnet-angular/actions/workflows/api-build.yml">
    <img src="https://github.com/nitin27may/clean-architecture-docker-dotnet-angular/actions/workflows/api-build.yml/badge.svg" alt="API Build">
  </a>
  <a href="https://github.com/nitin27may/clean-architecture-docker-dotnet-angular/actions/workflows/jekyll-gh-pages.yml">
    <img src="https://github.com/nitin27may/clean-architecture-docker-dotnet-angular/actions/workflows/jekyll-gh-pages.yml/badge.svg" alt="Docs">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License">
  </a>
  <a href="CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg" alt="Contributions Welcome">
  </a>
  <a href="https://github.com/nitin27may/clean-architecture-docker-dotnet-angular/stargazers">
    <img src="https://img.shields.io/github/stars/nitin27may/clean-architecture-docker-dotnet-angular.svg?style=social" alt="GitHub stars">
  </a>
  <br>
  <img src="https://img.shields.io/badge/Angular-22-512BD4.svg" alt="Angular 22">
  <img src="https://img.shields.io/badge/.NET-11-512BD4.svg" alt=".NET 11">
  <img src="https://img.shields.io/badge/PostgreSQL-18-336791.svg" alt="PostgreSQL 18">
  <img src="https://img.shields.io/badge/Aspire-17-6C3483.svg" alt=".NET Aspire 17">
</p>

<p align="center">
  
![Application Demo](docs/screenshots/clean-architecture-demo.gif)
  
<em>Contact Management Application with Role-Based Access Control</em>
</p>

## What is this?

A production-ready **full-stack starter kit** built with modern technologies and best practices:

- **Frontend**: Angular 22 with signals, Material Design, TailwindCSS v4, and Fluent Design
- **Backend**: .NET 11 API with Clean Architecture and Scalar API documentation
- **Database**: PostgreSQL 18 with pgAdmin and Dapper ORM
- **Orchestration**: .NET Aspire 17 for local development with service discovery
- **DevOps**: Docker, GitHub Actions, NGINX

Perfect for developers who want to **focus on business logic** instead of configuring infrastructure.

> **License policy:** this repo is MIT and is meant to be forked into your own project, so
> every dependency here stays under a permissive license (MIT/Apache 2.0) with no commercial
> tier or reciprocal obligation attached. When a library the project used moved to a dual
> license — AutoMapper's shift to RPL-1.5/commercial in mid-2025 — it was replaced rather than
> pinned or paid for. See [ADR 0001](docs/adr/0001-permissive-license-dependency-policy.md)
> for the reasoning.

## Why Clean Architecture?

<p align="center">
  <img src="docs/screenshots/clean-architecture.png" alt="Clean Architecture Diagram" width="60%">
</p>

Clean Architecture provides **significant benefits** for your application:

- ✅ **Maintainability**: Separate concerns to make your code easier to understand and modify
- ✅ **Testability**: Independent components that can be tested in isolation
- ✅ **Flexibility**: Swap frameworks or technologies without rewriting your core business logic
- ✅ **Scalability**: Grow your application with a clear structure that new team members can quickly understand

[Clean Architecture Series](./docs/architecture-series.md) - Read more about it!

## Quick Start

### Option 1: Using .NET Aspire (Recommended for Development)

**.NET Aspire** provides a streamlined local development experience with automatic service discovery, health monitoring, and an integrated dashboard.

#### Prerequisites

> **Important**: Make sure you have the correct versions installed before proceeding.

- [.NET SDK 11.0](https://dotnet.microsoft.com/download/dotnet/11.0) or later
- [Node.js 26 LTS](https://nodejs.org/) (avoid odd-numbered, non-LTS releases) and [pnpm](https://pnpm.io/installation) 10 (the repo pins 10.33.0 via `packageManager`; with Corepack or pnpm 10+, it is selected automatically)
- [Docker Desktop](https://www.docker.com/products/docker-desktop) (for PostgreSQL container)

#### Steps

```bash
# Clone the repository
git clone https://github.com/nitin27may/clean-architecture-docker-dotnet-angular.git clean-app
cd clean-app

# IMPORTANT: Install Angular dependencies first
cd frontend
npm install
cd ..

# Run with Aspire
dotnet run --project aspire/AppHost
```

🔗 Then access:
- **Aspire Dashboard**: https://localhost:17178 (see all services, logs, traces)
- **Frontend**: http://localhost:4200
- **API**: Check Aspire dashboard for the assigned port
- **Scalar API Docs**: `{API_URL}/scalar/v1`
- **pgAdmin**: Check Aspire dashboard for the assigned port

### Option 2: Using Pre-built Images (Fastest)

Run the application instantly using pre-built images from GitHub Container Registry - **no build required**:

```bash
# Clone the repository
git clone https://github.com/nitin27may/clean-architecture-docker-dotnet-angular.git clean-app
cd clean-app

# Create .env file (required)
cp .env.example .env

# Run with pre-built images from GHCR
docker compose -f docker-compose.ghcr.yml up -d
```

> 💡 **Tip**: Use `docker compose -f docker-compose.ghcr.yml pull` to fetch the latest images before starting.

### Option 3: Using Docker Compose (Build Locally)

Build and run all services locally:

```bash
# Clone the repository
git clone https://github.com/nitin27may/clean-architecture-docker-dotnet-angular.git clean-app
cd clean-app

# Create .env file (required)
cp .env.example .env

# Build and start all services
docker-compose up --build
```

🔗 Then access (for both Option 2 & 3):
- Frontend: http://localhost
- API: http://localhost/api
- Scalar API Docs: http://localhost/scalar/v1
- pgAdmin: http://localhost:5050

### Upgrading from PostgreSQL 18

The compose files now run PostgreSQL 19 on a new volume (`postgres19_data`). A PostgreSQL 19 server cannot read PostgreSQL 18 data files, so an existing database has to be dumped and restored. Your old `postgres18_data` volume is not modified or removed. Fresh installs need none of this.

Run these with the same compose file you normally use (add `-f docker-compose.ghcr.yml` for the pre-built images):

```bash
# 1. Before pulling this change, with the PostgreSQL 18 stack still running:
#    stop everything that writes, then dump the database.
docker compose stop api frontend nginx pgadmin
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists' > contacts-pg18.sql
docker compose down            # no -v: keep the old volume

# 2. Update, then start only the database. It initialises with the seed data.
git pull
docker compose up -d postgres
until docker compose exec -T postgres pg_isready -h localhost; do sleep 2; done

# 3. Replace the seed data with your dump, then start the rest.
docker compose exec -T postgres sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < contacts-pg18.sql
docker compose up -d
```

If you already pulled the change, check out the previous commit, run step 1, then return to the current one. Keep `contacts-pg18.sql` and the old volume until you have checked the data. The dump contains user records and password hashes, so delete it afterwards and do not commit it.

### 👤 Default Users

| Username | Password | Role |
|----------|----------|------|
| nitin27may@gmail.com | P@ssword#321 | Admin |
| editor@gmail.com | P@ssword#321 | Editor |
| reader@gmail.com | P@ssword#321 | Reader |

## Key Features

<table>
  <tr>
    <td width="33%">
      <h3>Modern Frontend</h3>
      <ul>
        <li>Angular 22 with standalone components</li>
        <li>Signal-based state management</li>
        <li>Material Design + TailwindCSS v4</li>
        <li>Fluent Design System tokens</li>
        <li>Dark/light theme support</li>
        <li>Responsive mobile-first design</li>
        <li>Role-based routing and menu</li>
      </ul>
    </td>
    <td width="33%">
      <h3>Secure Backend</h3>
      <ul>
        <li>Clean Architecture implementation</li>
        <li>Generic Repository pattern</li>
        <li>JWT authentication</li>
        <li>Role-based permissions</li>
        <li>User activity logging</li>
        <li>Global exception handling</li>
        <li>Scalar API documentation</li>
        <li>PostgreSQL 18 with Dapper</li>
      </ul>
    </td>
    <td width="33%">
      <h3>DevOps Ready</h3>
      <ul>
        <li>.NET Aspire orchestration</li>
        <li>Docker containerization</li>
        <li>GitHub Actions workflows</li>
        <li>NGINX reverse proxy</li>
        <li>pgAdmin database management</li>
        <li>Multi-environment configs</li>
        <li>Database seeding</li>
      </ul>
    </td>
  </tr>
</table>

## Project Structure

```
clean-architecture-docker-dotnet-angular/
├── aspire/                      # .NET Aspire orchestration
│   ├── AppHost/                 # Aspire host application
│   │   └── AppHost.cs           # Service configuration
│   └── ServiceDefaults/         # Shared Aspire defaults
├── backend/                     # .NET 11 API (Clean Architecture)
│   ├── Contact.Api/             # API Layer (Controllers, Middleware)
│   ├── Contact.Application/     # Application Layer (Services, DTOs)
│   ├── Contact.Domain/          # Domain Layer (Entities, Interfaces)
│   ├── Contact.Infrastructure/  # Infrastructure Layer (Repositories)
│   └── Contact.Common/          # Shared utilities
├── frontend/                    # Angular 22 SPA
│   ├── src/app/@core/           # Core module (guards, interceptors, layout)
│   ├── src/app/feature/         # Feature modules (contact, user, admin)
│   └── src/app/styles/          # Global styles, Tailwind config
├── scripts/                     # Database initialization
│   ├── 01-init-db.sh            # Create database
│   └── 02-seed-data.sql         # Seed initial data
├── api-collection/              # Bruno API collection for testing
├── docs/                        # Documentation
├── loadbalancer/                # NGINX configuration
├── Contact.Api.sln              # .NET Solution file
├── docker-compose.yml           # Docker Compose (build locally)
├── docker-compose.ghcr.yml      # Docker Compose (pre-built GHCR images)
└── Dockerfile.api               # API Dockerfile
```

## Architecture

<p align="center">
  <img src="docs/screenshots/architecture.png" alt="Container Architecture" width="80%">
  <br>
  <em>Container Architecture Overview</em>
</p>

## Documentation

Comprehensive documentation is available:

- [Aspire Guide](./docs/aspire-guide.md) - Running with .NET Aspire
- [Development Guide](./docs/development-guide.md) - Get started with development
- [Frontend Documentation](./docs/frontend.md) - Angular architecture details
- [Backend Documentation](./docs/backend.md) - .NET API implementation
- [Docker Guide](./docs/docker-guide.md) - Container configuration
- [Feature List](./docs/visual-feature-guide.md) - Detailed feature breakdown
- [Clean Architecture Series](./docs/architecture-series.md) - In-depth articles
- [Roadmap](./docs/roadmap.md) - Upcoming features

## Technology Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Frontend | Angular | 22.3 |
| UI Components | Angular Material | 22.3 |
| CSS Framework | TailwindCSS | 4.3 |
| Backend | .NET | 11.0 |
| API Docs | Scalar | 3.2 |
| Database | PostgreSQL | 18 |
| ORM | Dapper | 2.1 |
| Orchestration | .NET Aspire | 17.0 |
| Containerization | Docker | Latest |

## 🤝 Contributing

We welcome contributions! See our [contributing guide](./CONTRIBUTING.md) for details on how to get involved.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For questions or support, please contact Nitin Singh at nitin27may@gmail.com.

## Star the Repository

If you find this project useful, please consider giving it a star on GitHub to show your support!
