# SmartInspect AI (Inspect-iq) · Backend

A Spring Boot backend for running **surprise inspections of public institutions** (schools, hostels, care homes). Admins manage institutions and inspectors, trigger random surprise inspections, and review alerts; inspectors submit inspection reports and evidence. Attendance history is packaged into features for an AI risk-analysis service.

![Java 21](https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 3.2](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis 7](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

> **Status: work in progress.** The Java backend (auth, roles, inspections, caching) is in place. The Python AI service it calls (`AI_SERVICE_URL`) is not built yet, so `/api/ai/*` endpoints need that service running.

## Features

- **Stateless JWT auth** (`jjwt` 0.12) with a custom `JwtAuthFilter` and `JwtAuthEntryPoint` for clean `401` responses.
- **Role-based access** with `@PreAuthorize`: `ADMIN` manages institutions, inspectors, alerts and attendance; `INSPECTOR` submits inspections and evidence.
- **Surprise inspections:** `POST /api/inspections/surprise` picks a random active institution and an available inspector with `SecureRandom`, assigns the inspection and updates the inspector's workload.
- **Redis caching** of institutions, inspections and alerts (`@Cacheable`, 10-minute TTL), evicted when a surprise inspection changes the data.
- **AI integration layer:** `AIIntegrationService` builds a 30-day feature payload (attendance, complaints, past inspections) and sends it to an external model service via `WebClient`, then stores the prediction.
- **Consistent API responses** through an `ApiResponse<T>` wrapper and a `GlobalExceptionHandler`.
- **Docker Compose** setup for the app, MySQL 8 and Redis 7, with seed data in `data.sql`.

## Architecture

```text
Client ──► JwtAuthFilter ──► Controller ──► Service ──► Repository ──► MySQL
                                              │
                                              ├──► Redis (cache)
                                              └──► AI service (WebClient, Python, planned)
```

Domain: `Institution`, `Inspector`, `Inspection`, `Evidence`, `Attendance`, `Complaint`, `Alert`, `AIPrediction`, `User`.

## API overview

| Area | Endpoints | Role |
| :--- | :--- | :--- |
| Auth | `POST /api/auth/login` | public |
| Institutions | `GET/POST /api/institutions`, `GET/PUT /api/institutions/{id}` | ADMIN |
| Inspectors | `GET /api/inspectors`, `GET /api/inspectors/{id}` | ADMIN |
| Inspections | `GET /api/inspections`, `POST /api/inspections/surprise` | ADMIN |
| Inspections | `GET /api/inspections/{id}`, `GET /api/inspections/inspector/{inspectorId}` | ADMIN, INSPECTOR |
| Inspections | `POST /api/inspections/{id}/submit` | INSPECTOR |
| Evidence | `POST /api/evidence`, `GET /api/evidence/{inspectionId}` | INSPECTOR (+ ADMIN read) |
| Attendance | `POST /api/attendance`, `GET /api/attendance/{institutionId}` | ADMIN |
| Alerts | `GET /api/alerts`, `GET /api/alerts/{id}`, `PUT /api/alerts/{id}/read` | ADMIN |
| AI | `POST /api/ai/analyze/{institutionId}`, `GET /api/ai/predictions/{institutionId}` | ADMIN |

Full request and response examples are in [`API_DOCUMENTATION.md`](API_DOCUMENTATION.md).

## Run locally

Prerequisites: Java 21, Maven, MySQL 8 and Redis (or Docker).

Set the environment variables listed in [`.env.example`](.env.example) (database credentials, `JWT_SECRET`, Redis host, `AI_SERVICE_URL`), then:

```bash
mvn spring-boot:run
```

With Docker:

```bash
docker compose up --build
```

The API runs on `http://localhost:8080`. Demo accounts seeded by `data.sql` are listed in [`API_DOCUMENTATION.md`](API_DOCUMENTATION.md).

## Roadmap

- Python AI service for institution risk scoring
- Geo-verified inspector check-in (`GeoUtils` distance check is written but not wired in yet)
- Integration tests for the inspection flow
