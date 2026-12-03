# Architecture (proposed, not approved)

## System flow
Browser (static front end) -> API (serverless) -> AI provider. API also talks to Postgres and the payment provider (webhook).

## Data model (ERD)
```mermaid
erDiagram
  USER ||--o{ CV : owns
  CV ||--o{ CV_VERSION : has
  USER ||--o{ AI_REQUEST : makes
  USER ||--o{ ORDER : places
  USER { uuid id PK
    string email
    string plan
    datetime created_at
    datetime deleted_at }
  CV { uuid id PK
    uuid user_id FK
    string title
    datetime updated_at }
  CV_VERSION { uuid id PK
    uuid cv_id FK
    json content
    datetime created_at }
  AI_REQUEST { uuid id PK
    uuid user_id FK
    string kind
    int input_chars
    int tokens_used
    datetime created_at }
  ORDER { uuid id PK
    uuid user_id FK
    string provider_ref
    string status
    datetime created_at }
```
AI_REQUEST stores sizes and counts only, never CV text.

## API (draft)
| Endpoint | Purpose | Auth |
|---|---|---|
| POST /api/auth/login, /logout | Sessions | none / session |
| GET/POST/PUT/DELETE /api/cv | CRUD for the user's CVs | session |
| POST /api/ai/summary, /bullets, /review | AI actions; body: CV subset, job text; returns plain text | session + quota |
| POST /api/export | Gate paid exports | session + plan |
| POST /api/payments/webhook | Payment events | provider signature |
| DELETE /api/account | Delete account and data | session |

## Security
Key server-side; input validation and size caps; rate limits; parameterised queries; secure session cookies; CSRF protection; webhook signature check; no CV text in logs; dependency and secret scanning in CI.

## Folder structure (target)
`src/web`, `src/api`, `src/shared`, `tests/`, `docs/`, `compliance/`, `.github/workflows`.

## Testing strategy
Unit tests for parsing, keyword match and quota logic; API tests for auth, limits and deletion; a fixed set of sample CVs to check the AI never adds facts; accessibility checks; manual end-to-end test before each release.
