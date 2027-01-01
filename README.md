# Testa

**Testa** is a web-based test management platform for organizing software projects and managing the relationship between requirements, test scenarios, automated unit tests, and test execution results.

The platform combines a React and TypeScript frontend with a Spring Boot REST API and PostgreSQL database. Automated tests are executed by a separately deployed Test Runner service, keeping test execution independent from the main application.

## Project Background

Testa was developed as a team project as part of the CENG413
Software Quality course at Istanbul Okan University.

The project was built collaboratively, with team members
contributing to different parts of the system, including
the frontend, backend, test automation, and deployment.

## Features

- **Project management** — create and manage projects and their members.
- **Planning and hierarchy** — organize work into Epics and Sprints with date ranges and sprint goals.
- **Requirements management** — define requirements, priorities, descriptions, acceptance criteria, and planning assignments.
- **Test scenarios** — connect scenarios to requirements and associate the relevant unit tests with each scenario.
- **Unit test registry** — discover compiled JUnit tests published by the external Test Runner and register them in a project.
- **Test execution** — run registered unit tests or complete test scenarios through the Test Runner and review execution results.
- **Traceability** — follow the relationship between project planning items, requirements, scenarios, and tests.
- **User and access management** — authenticate users, manage project membership, and control access to project data.

## Architecture

```text
                    ┌──────────────────────┐
                    │   React + TypeScript │
                    │       Frontend       │
                    └──────────┬───────────┘
                               │ HTTP / REST
                    ┌──────────▼───────────┐
                    │     Spring Boot      │
                    │      Backend         │
                    └──────┬────────┬──────┘
                           │        │
                 ┌─────────▼───┐    │ Server-to-server API
                 │ PostgreSQL  │    │
                 │  Database   │    ▼
                 └─────────────┘  ┌─────────────────────┐
                                  │    Test Runner      │
                                  │  Maven + JUnit 5    │
                                  │  Demo test project  │
                                  └─────────────────────┘
```

The browser communicates with the Testa backend. The backend communicates with PostgreSQL and, when configured, the external Test Runner. The browser does not call the Test Runner directly.

The Test Runner is a separate service and is not started by the main Testa Docker Compose configuration. It is responsible for discovering, compiling, and executing the JUnit tests in its configured demo project.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router, Tailwind CSS, Lucide React |
| Backend | Java 21, Spring Boot 4, Spring MVC, Spring Data JPA, Spring Security, Bean Validation |
| Database | PostgreSQL 16 |
| Automated testing | JUnit 5, Maven, external Test Runner service |
| Containerization | Docker, Docker Compose |

## Repository Structure

```text
.
├── backend/             # Spring Boot REST API and business logic
├── frontend/            # React + TypeScript application
├── testa-runner/        # Test Runner service source
├── demo_app/            # Demo application used for automated test execution
├── Dockerfile           # Combined frontend/backend production image
├── docker-compose.yml   # Local application and PostgreSQL services
├── .env.example         # Example environment configuration
└── README.md
```

## Prerequisites

For the Docker-based setup:

- Git
- Docker Engine or Docker Desktop
- Docker Compose v2
- An external Test Runner endpoint and API token if you want to use unit-test discovery and execution

For development without Docker:

- Java 21
- Node.js 22 or later
- npm
- PostgreSQL 16

## Getting Started with Docker Compose

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Testa
```

### 2. Configure environment variables

Create a local `.env` file from the example:

```bash
cp .env.example .env
```

Edit `.env` and configure the database credentials, initial system account, and Test Runner connection:

```dotenv
POSTGRES_DB=testa
POSTGRES_USER=testa
POSTGRES_PASSWORD=change-this-local-database-password

SYSTEM_ACCOUNT_NAME=Testa System Account
SYSTEM_ACCOUNT_EMAIL=admin@testa.local
SYSTEM_ACCOUNT_PASSWORD=change-this-initial-password

TESTER_BASE_URL=http://localhost:8081
TESTER_API_TOKEN=replace-with-your-runner-token
```

`TESTER_BASE_URL` must be reachable from the backend container, not just from the host browser. If the Test Runner runs on another machine, use its reachable address instead of `localhost`. The token must match the token configured on the Test Runner.

> Keep `.env` private. Never commit database passwords, system-account credentials, or Test Runner tokens to Git.

### 3. Build and start the application

```bash
docker compose up --build -d
```

Check the service status:

```bash
docker compose ps
```

Follow logs:

```bash
docker compose logs -f
```

The frontend is exposed on port `80` by the supplied Compose configuration. Open:

```text
http://localhost
```

The backend runs internally on port `8080`. The frontend's web server proxies API requests to the backend.

### 4. First login

On the first startup with an empty database, Testa initializes the system account using `SYSTEM_ACCOUNT_EMAIL` and `SYSTEM_ACCOUNT_PASSWORD` from `.env`.

Sign in with those configured credentials and change the initial password if appropriate. The initializer creates the account only when it does not already exist; changing the environment variable later does not overwrite an existing account's password.

## Local Development

### Backend

Make sure PostgreSQL is running and create a database matching your local configuration. Then configure the backend environment variables, for example:

```bash
cd backend
./mvnw spring-boot:run
```

The backend listens on port `8080` by default.

To run backend tests:

```bash
./mvnw test
```

### Frontend

In a separate terminal, start the frontend development server:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite development URL shown in the terminal (normally `http://localhost:5173`). The Vite configuration proxies API requests to the local backend.

Useful frontend commands:

```bash
npm run typecheck
npm run build
```

## Test Runner Integration

Testa integrates with a separately deployed Test Runner through the backend. Configure these environment variables for the backend:

| Variable | Description |
|---|---|
| `TESTER_BASE_URL` | Base URL of the Test Runner API, such as `http://runner-host:8081` |
| `TESTER_API_TOKEN` | Bearer token used for backend-to-runner authentication |

The integration supports retrieving the available compiled tests and requesting test execution. The Test Runner operates on its configured demo project and uses Maven/JUnit to execute tests. Testa stores project-level test registrations, scenarios, and execution information.

If the Test Runner is unavailable or not configured, project planning and requirement management can still be used, but test discovery and execution require the external service.

## Data Persistence

PostgreSQL data is stored in the named Docker volume `testa-postgres-data`. Restarting or recreating containers does not remove this volume.

Stop the application while preserving the database:

```bash
docker compose down
```

Start it again:

```bash
docker compose up -d
```

**Warning:** The following command removes the Compose volumes, including the PostgreSQL database and all stored Testa data:

```bash
docker compose down --volumes
```

Use it only when you intentionally want to reset the local environment.

## Security Notes

- Do not commit `.env` or real credentials.
- Use a strong, unique password for the system account and database.
- Keep `TESTER_API_TOKEN` on the backend side; it must not be exposed in frontend configuration.
- In production, serve the application over HTTPS and configure secure session cookies (`SESSION_COOKIE_SECURE=true`).
- Restrict access to the PostgreSQL database and Test Runner ports to trusted services.

## Troubleshooting

**Docker cannot connect to the daemon**

Start Docker Desktop or the Docker Engine and verify it with:

```bash
docker info
```

**Backend cannot connect to PostgreSQL**

Check the database container and backend logs:

```bash
docker compose ps
docker compose logs backend postgres
```

Confirm that the database name, username, and password in `.env` match the Compose configuration.

**Test Runner is unavailable**

Check that `TESTER_BASE_URL` is reachable from the backend container and that `TESTER_API_TOKEN` matches the Runner configuration. Then inspect backend logs:

```bash
docker compose logs -f backend
```

**Changes are not reflected in the Docker deployment**

Rebuild the affected image(s):

```bash
docker compose up --build -d
```
