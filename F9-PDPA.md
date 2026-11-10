# F9 · PDPA (Personal Data Protection)

> [← System Overview](Overview) · Main code: `backend/src/routes/pdpa.routes.ts`, `backend/src/services/pdpa/data-exporter.ts`, `backend/src/db/models/consent-record.ts`, `requireConsent` in `backend/src/middleware/auth.ts`

## Purpose

Let users exercise their rights under Thailand's Personal Data Protection Act (PDPA).

| Right | In this feature |
|---|---|
| Give or withdraw consent | `POST /api/pdpa/consent`, stored as an append-only history |
| Data portability | `GET /api/pdpa/export` downloads a JSON file |
| Erasure | `POST /api/pdpa/delete` anonymises and closes the account |

The same data-minimisation idea applies across the system: government PDFs are not stored ([F2](F2-TOR-Search-and-Detail)), and bidder names and tax IDs are not read from egp2 ([F3](F3-Data-Ingestion)).

UI status: API only (Thai/English strings are already prepared in `i18n.ts`).

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])

    subgraph F9["F9 PDPA"]
        UC1(["View consent status"])
        UC2(["Give / withdraw consent"])
        UC3(["Download my data"])
        UC4(["Delete my account"])
    end

    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
```

*Delete my account* **includes** retyping your own email to confirm. A middleware use case, *check consent before processing* (`requireConsent`), is designed but not used yet.

## API

| Method | Path | Body / Query | Description |
|---|---|---|---|
| GET | `/api/pdpa/consent` | — | Latest consent per `purpose` |
| POST | `/api/pdpa/consent` | `{ purpose, granted, scope? = "all" }` | New record with IP (`x-forwarded-for` / `x-real-ip`) and user agent (201) |
| GET | `/api/pdpa/export` | `format=json` (default) | File `icheertor-data-export-<timestamp>.json` |
| POST | `/api/pdpa/delete` | `{ confirmEmail }` | Must match the user's own email |

### Export file contents

```json
{
  "exportDate": "2026-11-10T06:00:00.000Z",
  "user": { "email": "...", "name": "...", "googleId": "[REDACTED]", "role": "user" },
  "vendorProfile": { },
  "bookmarks": [{ "torRecordId": { "title": "...", "agencyName": "..." } }],
  "corrections": [],
  "consentRecords": [],
  "notifications": []
}
```

Notifications are limited to the latest 100; `googleId` is redacted.

### Delete response

```json
{ "data": { "scheduledAt": "2026-11-10T06:00:00.000Z", "completionBy": "2026-12-10T06:00:00.000Z" } }
```

## Sequence diagrams

### Give consent

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant R as POST /api/pdpa/consent
    participant DB as consentrecords

    U->>R: { purpose: "data_processing", granted: true }
    alt purpose missing or granted not boolean
        R-->>U: 400
    else
        R->>R: Read IP and user agent from headers
        R->>DB: ConsentRecord.create (never updates old records)
        R-->>U: 201
    end
```

### Export data

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant R as GET /api/pdpa/export
    participant X as DataExporter
    participant DB as MongoDB

    U->>R: GET /api/pdpa/export?format=json
    R->>X: exportUserData(userId)
    par
        X->>DB: User.findById
    and
        X->>DB: VendorProfile.findOne
    and
        X->>DB: Bookmark.find + populate TOR (title, agency)
    and
        X->>DB: UserCorrection.find
    and
        X->>DB: ConsentRecord.find
    and
        X->>DB: Notification.find (latest 100)
    end
    X->>X: googleId = [REDACTED]
    X-->>R: Combined data
    R-->>U: Content-Disposition attachment (.json)
```

### Delete account

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant R as POST /api/pdpa/delete
    participant DB as users

    U->>R: { confirmEmail }
    alt Email does not match the JWT
        R-->>U: 400 "Email confirmation does not match"
    else Matches
        R->>DB: deletedAt = now, name = "Deleted User",<br/>email = deleted-{id}@icheertor.local, avatarUrl = null, status = banned
        R-->>U: 200 { scheduledAt, completionBy = +30 days }
        Note over U,DB: Next Google sign-in is refused because status = banned
    end
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class PdpaRoutes {
        <<router>>
        +GET /consent
        +POST /consent
        +GET /export
        +POST /delete
    }
    class DataExporter {
        <<service>>
        +exportUserData(userId)
    }
    class ConsentRecord {
        <<model>>
        +userId
        +purpose
        +granted
        +scope
        +ipAddress
        +userAgent
    }
    class User {
        <<model>>
    }
    class VendorProfile {
        <<model>>
    }
    class Bookmark {
        <<model>>
    }
    class UserCorrection {
        <<model>>
    }
    class Notification {
        <<model>>
    }

    PdpaRoutes ..> DataExporter
    PdpaRoutes ..> ConsentRecord
    PdpaRoutes ..> User
    DataExporter ..> User
    DataExporter ..> ConsentRecord
    DataExporter ..> VendorProfile
    DataExporter ..> Bookmark
    DataExporter ..> UserCorrection
    DataExporter ..> Notification
```

All routes pass through `authenticate` ([F1](F1-Authentication-and-Roles)). The F1 middleware `requireConsent(purpose)` also reads `ConsentRecord`.

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USERS ||--o{ CONSENTRECORDS : "userId"
    USERS ||--o| VENDORPROFILES : "exported"
    USERS ||--o{ BOOKMARKS : "exported"
    USERS ||--o{ USERCORRECTIONS : "exported"
    USERS ||--o{ NOTIFICATIONS : "exported"

    USERS {
        ObjectId _id PK
        string email
        string name
        string avatarUrl
        string status
        date deletedAt
    }
    CONSENTRECORDS {
        ObjectId _id PK
        ObjectId userId FK
        string purpose
        boolean granted
        string scope
        string ipAddress
        string userAgent
        date createdAt
    }
    VENDORPROFILES {
        ObjectId _id PK
        ObjectId userId FK
    }
    BOOKMARKS {
        ObjectId _id PK
        ObjectId userId FK
    }
    USERCORRECTIONS {
        ObjectId _id PK
        ObjectId userId FK
    }
    NOTIFICATIONS {
        ObjectId _id PK
        ObjectId userId FK
    }
```

Index: `consentrecords { userId, purpose, createdAt }` to find the latest consent.

## Findings

| Issue | Impact | Suggested fix |
|---|---|---|
| `requireConsent` is not used by any route | Consent is not enforced before processing personal data | Add it to routes that process personal data, e.g. profile and match |
| `GET /consent` runs `aggregate` with `$match: { userId: req.user.id }`; the id is a string but the field is an ObjectId, and aggregate does not cast | Likely always returns an empty list; worth testing | `new Types.ObjectId(req.user.id)` |
| Account deletion only anonymises `users`; nothing later deletes profile, bookmarks, corrections, consent or notifications | The response promises completion within 30 days, but no job does it | A deletion job for related data |
| IP is read straight from `x-forwarded-for` | Clients can spoof it unless behind a trusted proxy | Configure `trust proxy` and use `req.ip` |
