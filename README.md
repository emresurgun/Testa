# Testa

Testa is a requirements-to-test traceability platform. It helps teams manage projects, epics, sprints, and requirements; connect requirements to test scenarios and automated unit tests; and execute those tests through an external runner. This makes it easier to understand which requirements are covered by which tests and whether those tests pass.

> Developed collaboratively as a team project for the CENG413 Software Quality course at Istanbul Okan University.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Layout](#repository-layout)
- [Quick Start](#quick-start-docker-compose)
- [Configuration](#configuration)
- [Connecting the Test Runner](#connecting-the-test-runner)
- [Local Development](#local-development)
- [API Overview](#api-overview)
- [Data Reset](#data-reset)
- [Team Project](#team-project)
- [Further Documentation](#further-documentation)
- [License](#license)

## Features

- **Project management:** Create projects, manage members, and assign project-level roles such as Project Manager.
- **Planning hierarchy:** Organize work using Projects, Epics, Sprints, and Requirements. A requirement belongs to one epic and can be planned into at most one sprint. The backend enforces date-related rules between epics and sprints.
- **Requirements traceability:** View requirements together with their linked test scenarios and unit tests.
- **Test scenarios and unit tests:** Connect test scenarios and JUnit tests to requirements through a stable `automationKey`.
- **Test execution:** Trigger test runs from the UI, follow execution status, and inspect individual test results, including status, duration, and error summaries.
- **User management:** Manage users, activation/deactivation, password changes, and a protected system account. User history is preserved when accounts are deactivated.
- **Security:** Session-based authentication with Spring Security and CSRF protection.

## Architecture

```text
                       ┌────────────────────────────┐
 Browser ───────────►  │  Frontend (React + Nginx)  │
                       │  serves SPA, proxies /api  │
                       └─────────────┬──────────────┘
                                     │ /api/v1
                       ┌─────────────▼──────────────┐        ┌──────────────────┐
                       │  Backend (Spring Boot)     │───────►│  PostgreSQL 16   │
                       │  REST API, auth, domain    │        └──────────────────┘
                       └─────────────┬──────────────┘
                                     │ Bearer token (server-to-server)
                       ┌─────────────▼──────────────┐        ┌──────────────────┐
                       │  Testa Runner (Spring Boot)│───────►│  Demo Orders API │
                       │  discovers + runs JUnit    │ builds │  (system under   │
                       └────────────────────────────┘ & runs │  test)           │
                                                             └──────────────────┘
```

The browser does not communicate directly with the Testa Runner. Test execution requests are sent from the Testa backend to the runner using an API token. The runner discovers and executes JUnit tests in the configured target project and returns execution results to the backend.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 4.2, Spring Web MVC, Spring Data JPA, Spring Security, Bean Validation |
| Database | PostgreSQL 16 |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router |
| Runner | Java 21, Spring Boot, Maven, JUnit |
| Demo application | Java 21, Spring Boot, H2, JUnit, AssertJ, Mockito, MockMvc |
| Infrastructure | Docker, Docker Compose, Nginx |

## Repository Layout

```text
Testa/
├── backend/          Spring Boot API (auth, projects, epics, sprints, requirements, tests, runs)
├── frontend/         React SPA, Nginx configuration, and API contract documentation
├── testa-runner/     Independent service that discovers and executes JUnit tests
├── demo_app/         Sample order-management API used as the system under test
├── docker-compose.yml
├── Dockerfile        Single-image build (frontend bundled into the Spring Boot jar)
└── .env.example
```

## Quick Start (Docker Compose)

### Requirements

- Git
- Docker Desktop, or Docker Engine with the Docker Compose plugin

Make sure Docker is running and available:

```sh
docker info
```

### 1. Clone the repository

```sh
git clone https://github.com/emresurgun/Testa.git
cd Testa
cp .env.example .env
```

### 2. Configure environment variables

Open `.env` and configure the required values, including `TESTER_BASE_URL` and `TESTER_API_TOKEN`. Docker Compose requires both values to be non-empty.

If you have not configured a runner yet, you can use placeholder values such as `http://localhost:8081` and a local test token. The main application can still be used, but test discovery and execution will not work until a reachable runner is configured.

### 3. Build and start the application

```sh
docker compose up --build
```

Docker Compose starts the services in dependency order: PostgreSQL, backend, and frontend. The backend waits for the database, and the frontend waits for the backend health check.

Open the application at:

```text
http://localhost
```

Nginx listens on port 80 and forwards `/api` requests to the backend, keeping the browser on a single origin.

### First login

On the first start with an empty database, the application creates a protected system account.

| Field | Default |
|---|---|
| Email | `admin@testa.local` |
| Password | `TestaLocal2026!` |

Change the password after signing in. For anything other than a local setup, configure your own credentials in `.env` before the first start. The account is created only if it does not already exist; changing `SYSTEM_ACCOUNT_PASSWORD` later does not reset an existing password.

## Configuration

Application configuration is provided through environment variables in the root `.env` file. The file is git-ignored and must not be committed.

| Variable | Description | Default |
|---|---|---|
| `POSTGRES_DB` | Database name | `testa` |
| `POSTGRES_USER` | Database user | `testa` |
| `POSTGRES_PASSWORD` | Database password (required) | None |
| `SYSTEM_ACCOUNT_NAME` | Display name of the system account | `Testa System Account` |
| `SYSTEM_ACCOUNT_EMAIL` | System account email (required) | None |
| `SYSTEM_ACCOUNT_PASSWORD` | System account password (required) | None |
| `TESTER_BASE_URL` | Base URL of the Testa Runner (required by Compose) | None |
| `TESTER_API_TOKEN` | Shared token for backend-to-runner requests (required by Compose) | None |
| `SESSION_COOKIE_SECURE` | Set to `true` when served over HTTPS | `false` |

## Connecting the Test Runner

The Testa Runner is a separate service and is intentionally not included in the main Docker Compose setup. It needs a target Java/Maven project containing the tests to discover and execute. The repository includes `demo_app/` as an example system under test.

### 1. Start the runner

Java 21 is required.

**Linux / macOS**

```sh
cd testa-runner

export TESTA_DEMO_PATH="../demo_app"
export TESTER_API_TOKEN="local-test-token"

sh ./mvnw spring-boot:run
```

**Windows PowerShell**

```powershell
cd testa-runner

$env:TESTA_DEMO_PATH = "..\demo_app"
$env:TESTER_API_TOKEN = "local-test-token"

.\mvnw.cmd spring-boot:run
```

The runner listens on `http://localhost:8081` by default.

| Runner variable | Description | Default |
|---|---|---|
| `TESTER_PORT` | Server port | `8081` |
| `TESTER_BIND_ADDRESS` | Bind address | `127.0.0.1` |
| `TESTA_DEMO_PATH` | Path to the target Java project | `../testa-demo-orders` |
| `TESTER_DATA_PATH` | Location for execution data | `./runner-data` |
| `TESTER_API_TOKEN` | API token used to authenticate requests | Not set |

### 2. Configure the backend connection

Set the runner URL and the same API token in the root `.env` file:

```env
TESTER_BASE_URL=http://host.docker.internal:8081
TESTER_API_TOKEN=local-test-token
```

Because the backend runs inside a container, `localhost` refers to the backend container itself, not the host machine. `host.docker.internal` works on Docker Desktop. On Linux, you may need an `extra_hosts` entry.

If the runner must be reached from another container, configure `TESTER_BIND_ADDRESS=0.0.0.0` and restrict network access appropriately. Avoid exposing the runner publicly.

### 3. Recreate the backend

```sh
docker compose up -d --force-recreate backend
```

The runner exposes the following authenticated endpoints:

- `GET /api/v1/catalog`
- `POST /api/v1/executions`
- `GET /api/v1/executions/{executionId}`

Requests use the `Authorization: Bearer <token>` header. The runner processes one execution at a time and supports a queue of up to ten. See `testa-runner/README.md` for more details.

## Local Development

### Frontend with hot reload

You can keep PostgreSQL and the backend running in Docker while running the Vite development server locally.

```sh
docker compose up --build postgres backend
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:5173
```

Vite proxies `/api` requests to `http://localhost:8080`. If the backend port is not published by Docker Compose, add the following port mapping to the backend service:

```yaml
ports:
  - "8080:8080"
```

Run the frontend type check with:

```sh
npm run typecheck
```

### Backend without Docker

You need Java 21 and a running PostgreSQL instance.

```sh
cd backend

export DB_URL=jdbc:postgresql://localhost:5432/testa
export DB_USERNAME=testa
export DB_PASSWORD=your-password
export SYSTEM_ACCOUNT_EMAIL=admin@testa.local
export SYSTEM_ACCOUNT_PASSWORD=your-password

./mvnw spring-boot:run
```

### Demo application

`demo_app/` is a sample order-management REST API covering products and order lifecycle operations such as payment, shipping, and cancellation. Its JUnit tests use an `automationKey` (for example, `DEMO-ORD-001`) and are mapped through:

```text
src/test/resources/testa/test-catalog.json
```

Run all demo application tests:

```sh
cd demo_app
./mvnw test
```

Run tests associated with a single automation key:

```sh
./mvnw test -Dgroups=DEMO-ORD-001
```

See `demo_app/README.md` for the test catalog and result contract.

## API Overview

Base path: `/api/v1`.

Authentication is session-based and uses a CSRF token. Retrieve the token with `GET /api/v1/auth/csrf`.

| Area | Endpoints |
|---|---|
| Authentication | `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `PUT /auth/password` |
| Projects | `POST /projects`, `PUT/DELETE /projects/{id}`, `GET /projects/{id}/model`, `GET /me/projects` |
| Members | `/projects/{projectId}/members` |
| Epics | `GET/POST /projects/{id}/epics`, `PUT/DELETE /epics/{id}` |
| Sprints | `GET/POST /projects/{id}/sprints`, `PUT/DELETE /sprints/{id}` |
| Requirements | `GET/POST /projects/{id}/requirements`, `PUT/DELETE /requirements/{id}` |
| Test scenarios | `GET/POST /projects/{id}/test-scenarios`, `PUT/DELETE /test-scenarios/{id}` |
| Unit tests | `GET/POST /projects/{id}/unit-tests`, `GET/PUT/DELETE /unit-tests/{id}` |
| Test runs | `GET/POST /projects/{id}/test-runs`, `GET /test-runs/{id}` |
| Tester | `/projects/{projectId}/tester/catalog` |
| Users (admin) | `/admin/users`, `/users` |
| Health | `GET /healthz`, `GET /readyz` |

## Data Reset

PostgreSQL data is stored in the named Docker volume `testa-postgres-data` and persists across container restarts.

Stop the services without deleting the database volume:

```sh
docker compose down
```

Stop the services and delete all persisted database data, including the system account:

```sh
docker compose down --volumes
```

**Warning:** The second command permanently removes the data stored in the Compose-managed database volume.

## Team Project

Testa was developed collaboratively as a team project for the CENG413 Software Quality course at Istanbul Okan University.

The project brought together multiple areas of software engineering, including frontend and backend development, database integration, automated testing, system integration, and deployment. The repository represents the team's collaborative work; individual contributions should be described separately when presenting personal work or portfolio experience.

Thanks to Beril Feray Akçay, Rana Karaca, Ali Tunahan Başer and Murat Sönmez for their hard work in the project.

## Further Documentation

- `frontend/docs/EPIC_SPRINT_HIERARCHY.md` — planning hierarchy and date rules
- `frontend/docs/USER_MANAGEMENT.md` — user management contract
- `frontend/docs/AI_INTEGRATION.md` — integration of a model with the project insights panel
- `testa-runner/README.md` — runner API and behavior
- `demo_app/README.md` — demo system under test

## Screenshots 
<img width="2672" height="1522" alt="Overview" src="https://github.com/user-attachments/assets/44aae316-f6e6-4067-9fba-dcbc79b89d1f" />
<img width="2672" height="1522" alt="Trace-Tree" src="https://github.com/user-attachments/assets/8d5e3d9c-afd7-4620-b6e7-58619ca521b9" />
<img width="2672" height="1522" alt="Epics" src="https://github.com/user-attachments/assets/e909c9af-b056-4ec1-a681-8316d47c5682" />
<img width="2672" height="1522" alt="Sprints" src="https://github.com/user-attachments/assets/d56f3fa0-cbb2-4dd3-ad8a-12949437e5f9" />
<img width="2672" height="1522" alt="Requirements " src="https://github.com/user-attachments/assets/7c325257-9cd6-4a41-8065-9ea134242923" />
<img width="2672" height="1522" alt="Test Scenarios " src="https://github.com/user-attachments/assets/bfdc217c-2984-44f3-84d8-23c9ba4966d1" />
<img width="2672" height="1522" alt="Unit Tests" src="https://github.com/user-attachments/assets/d00215f5-95d8-4d9b-bec9-9e415fa2ca6b" />
<img width="2672" height="1522" alt="Test Runs" src="https://github.com/user-attachments/assets/9703b56c-10f3-42a0-ad75-01b5f8ae7147" />










