# SearchBugs Architecture Overview

## Architectural Style

SearchBugs uses a layered Clean Architecture model with Domain Driven Design and CQRS:

- `domain`: entities, enums, business contracts, and core rules
- `application`: use cases, command handlers, query handlers, DTOs, and orchestration services
- `infrastructure`: SQLAlchemy repositories, Redis cache integration, notifications, migrations, and external adapters
- `presentation`: FastAPI routes, schemas, dependency wiring, and Swagger/OpenAPI surface

## Backend Design

- `FastAPI` exposes synchronous-looking async endpoints and OpenAPI generation
- `SQLAlchemy 2.0` with `asyncpg` handles PostgreSQL persistence
- `Redis` stores transient workflow data such as password reset and email verification tokens
- `Repository Pattern` isolates persistence from domain logic
- `JWT` supports short-lived access tokens and longer-lived refresh tokens

## Frontend Design

- `React Router` controls authenticated and public route boundaries
- `TanStack Query` manages server state and cache invalidation
- `Zustand` holds auth state and persisted session tokens
- `Material UI` provides a consistent component system
- `Chart.js` powers dashboard analytics views

## Data Flow

1. Users authenticate through the auth module and receive JWT access/refresh tokens.
2. Project managers and admins create projects and invite role-based members.
3. Teams create issues through command-side workflows and review them through query-side screens.
4. Dashboard and search screens pull optimized read-side data for visualization and triage.

