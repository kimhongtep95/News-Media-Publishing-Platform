# SearchBugs Folder Structure

## Workspace

```text
KimHong/
├── searchbugs-bug-tracking-project-management/
│   ├── app/
│   │   ├── application/
│   │   ├── core/
│   │   ├── domain/
│   │   ├── infrastructure/
│   │   └── presentation/
│   ├── alembic/
│   ├── tests/
│   └── .github/workflows/
├── e-commerce-inventory-platform/
│   ├── src/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── store/
│   │   └── types/
│   └── .github/workflows/
├── location-agent-management-system/
│   └── .github/workflows/
└── news-media-publishing-platform/
    └── docs/
```

## Intent

- `searchbugs-bug-tracking-project-management` is the service and domain execution layer
- `e-commerce-inventory-platform` is the user-facing product interface
- `location-agent-management-system` is the runtime and deployment orchestration layer
- `news-media-publishing-platform` keeps architecture and onboarding documentation separate and shareable
