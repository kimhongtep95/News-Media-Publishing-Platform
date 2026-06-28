# SearchBugs Folder Structure

## Workspace

```text
KimHong/
├── searchbugs-api/
│   ├── app/
│   │   ├── application/
│   │   ├── core/
│   │   ├── domain/
│   │   ├── infrastructure/
│   │   └── presentation/
│   ├── alembic/
│   ├── tests/
│   └── .github/workflows/
├── searchbugs-web/
│   ├── src/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── store/
│   │   └── types/
│   └── .github/workflows/
├── searchbugs-platform/
│   └── .github/workflows/
└── searchbugs-docs/
    └── docs/
```

## Intent

- `searchbugs-api` is the service and domain execution layer
- `searchbugs-web` is the user-facing product interface
- `searchbugs-platform` is the runtime and deployment orchestration layer
- `searchbugs-docs` keeps architecture and onboarding documentation separate and shareable

