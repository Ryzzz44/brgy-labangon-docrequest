# Entity Relationship Diagram

MySQL database `brgy_labangon`. Tables are created by Hibernate from the classes in
`backend/src/main/java/ph/brgylabangon/docrequest/entity/`.

```mermaid
erDiagram
    RESIDENT ||--o{ DOCUMENT_REQUEST : "submits"
    RESIDENT ||--o{ PASSWORD_RESET_TOKEN : "resets password with"
    DOCUMENT_REQUEST ||--|{ TRANSACTION_HISTORY : "is logged in"
    STAFF ||--o{ ANNOUNCEMENT : "posts"

    RESIDENT {
        BIGINT id PK
        VARCHAR full_name
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR address
        VARCHAR contact_number
        LONGTEXT valid_id_image
        VARCHAR consent_version
        DATETIME consent_at
        DATETIME created_at
    }
    STAFF {
        BIGINT id PK
        VARCHAR full_name
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR position
        DATETIME created_at
    }
    DOCUMENT_REQUEST {
        BIGINT id PK
        VARCHAR reference_number UK
        BIGINT resident_id FK
        VARCHAR document_type
        VARCHAR purpose
        LONGTEXT valid_id_image
        VARCHAR status
        VARCHAR rejection_reason
        VARCHAR resident_seen_status
        BIT seen_by_staff
        BIT archived_by_resident
        BIT deleted_by_resident
        VARCHAR notif_cleared_status
        DATETIME created_at
        DATETIME updated_at
        DATETIME status_changed_at
    }
    TRANSACTION_HISTORY {
        BIGINT id PK
        BIGINT request_id FK
        VARCHAR actor_name
        VARCHAR actor_role
        VARCHAR action_type
        VARCHAR remarks
        DATETIME timestamp
        BIT dismissed_by_staff
    }
    PASSWORD_RESET_TOKEN {
        BIGINT id PK
        BIGINT resident_id FK
        VARCHAR token_hash
        DATETIME expires_at
        BIT used
        DATETIME created_at
    }
    ANNOUNCEMENT {
        BIGINT id PK
        VARCHAR title
        VARCHAR message
        VARCHAR level
        BIT active
        BIGINT staff_id FK
        DATETIME created_at
        DATETIME expires_at
    }
```

## Relationships

| Relationship | Type | Foreign key |
|---|---|---|
| A resident submits document requests | 1 to many (0..*) | `document_request.resident_id` -> `resident.id` |
| A request is logged in the transaction history | 1 to many (1..*) | `transaction_history.request_id` -> `document_request.id` |
| A staff member posts announcements | 1 to many (0..*) | `announcement.staff_id` -> `staff.id` |
| A resident can request password resets | 1 to many (0..*) | `password_reset_token.resident_id` -> `resident.id` |

## Allowed values

- `document_request.status`: PENDING, PROCESSED, READY_FOR_PICKUP, RELEASED, REJECTED, CANCELLED
- `announcement.level`: URGENT, IMPORTANT, INFO
- `transaction_history.action_type`: SUBMITTED, UPDATED, CANCELLED, PROCESSED, READY_FOR_PICKUP, RELEASED, REJECTED

Column notes: `status_changed_at` is when the status last changed (shown on resident notifications);
`notif_cleared_status` is the status whose notification the resident deleted; `dismissed_by_staff` hides a row
from staff notifications but keeps it in the activity log; `password_reset_token` stores only a SHA-256 hash.

To draw it for the documentation: MySQL Workbench > Database > Reverse Engineer > pick `brgy_labangon`.
