# SearchBugs ER Diagram

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    USERS ||--o{ PROJECT_MEMBERS : joins
    PROJECTS ||--o{ PROJECT_MEMBERS : contains
    PROJECTS ||--o{ ISSUES : tracks
    USERS ||--o{ ISSUES : reports
    USERS ||--o{ ISSUES : assigned_to

    USERS {
        uuid id PK
        string email
        string password_hash
        string full_name
        string role
        boolean is_email_verified
        string refresh_token_hash
        datetime created_at
    }

    PROJECTS {
        uuid id PK
        string name
        string key
        text description
        uuid owner_id FK
        boolean is_archived
        datetime created_at
    }

    PROJECT_MEMBERS {
        uuid project_id PK, FK
        uuid user_id PK, FK
        string role
    }

    ISSUES {
        uuid id PK
        string title
        text description
        uuid project_id FK
        uuid reporter_id FK
        uuid assignee_id FK
        string issue_type
        string priority
        string severity
        string status
        datetime due_date
        string sprint
        json labels
        json attachment_urls
        datetime created_at
        datetime updated_at
    }
```

