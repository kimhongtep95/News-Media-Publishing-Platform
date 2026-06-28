# SearchBugs Deployment Guide

## Local Development

1. Clone the four repositories into the same parent directory.
2. Copy the environment templates:
   - `searchbugs-api/.env.example` to `.env`
   - `searchbugs-platform/.env.example` to `.env`
3. From `searchbugs-platform`, run `docker compose up --build`.
4. Open the web app at `http://localhost:5173`.
5. Open Swagger at `http://localhost:8000/docs`.

## Production Recommendations

- Host PostgreSQL and Redis as managed services
- Build and publish versioned Docker images for API and web
- Inject secrets through the deployment platform instead of committed env files
- Put the API behind HTTPS and a reverse proxy or ingress layer
- Use background workers for real email delivery and notification fan-out

## GitHub Actions

- `searchbugs-api` runs unit tests on every push and pull request
- `searchbugs-web` runs type checks and a production build
- `searchbugs-platform` validates the Docker Compose definition

## Scaling Path

- Split notifications into a worker service if volume grows
- Add PostgreSQL full-text indexing for search-heavy workloads
- Introduce audit tables or event streaming for advanced activity timelines

