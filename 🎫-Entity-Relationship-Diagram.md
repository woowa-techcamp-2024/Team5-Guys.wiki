```mermaid
erDiagram
    PROJECTS ||--o{ APPS : has
    APPS ||--o{ LOGS : generates
    PROJECTS {
        bigint id PK
        varchar(100) name
        bit deleted
        datetime created_at
        datetime updated_at
    }
    APPS {
        bigint id PK
        bigint project_id FK
        varchar(100) name UNIQUE
        binary(16) app_key
        enum app_type
        bit deleted
        datetime created_at
    }
    LOGS {
        bigint id PK
        bigint app_id FK
        tinyint level
        text data
        datetime timestamp
    }

```