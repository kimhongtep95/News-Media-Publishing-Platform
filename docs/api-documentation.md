# SearchBugs API Documentation

## Swagger / OpenAPI

When the API is running, Swagger UI is available at:

- `http://localhost:8000/docs`

OpenAPI JSON is available at:

- `http://localhost:8000/api/v1/openapi.json`

## Authentication

### Register

- `POST /api/v1/auth/register`

Request body:

```json
{
  "email": "pm@example.com",
  "password": "Password123!",
  "full_name": "Project Manager",
  "role": "project_manager"
}
```

### Login

- `POST /api/v1/auth/login`

### Refresh Token

- `POST /api/v1/auth/refresh`

### Forgot Password

- `POST /api/v1/auth/forgot-password`

### Reset Password

- `POST /api/v1/auth/reset-password`

### Verify Email

- `GET /api/v1/auth/verify-email?token=...`

## Projects

- `GET /api/v1/projects`
- `POST /api/v1/projects`
- `POST /api/v1/projects/{project_id}/members`
- `POST /api/v1/projects/{project_id}/archive`

## Issues

- `POST /api/v1/issues`
- `GET /api/v1/issues/{issue_id}`
- `GET /api/v1/issues?project_id=...`
- `PATCH /api/v1/issues/{issue_id}`
- `POST /api/v1/issues/{issue_id}/assign`
- `DELETE /api/v1/issues/{issue_id}`
- `GET /api/v1/issues/search/results`

## Dashboard

- `GET /api/v1/dashboard/statistics`

