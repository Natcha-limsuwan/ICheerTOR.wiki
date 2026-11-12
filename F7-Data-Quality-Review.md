# F7 · Data Quality Review

> [← System Overview](Overview) · Main code: `backend/src/services/tor-review.ts`, `backend/src/services/ingestion/data-checks.ts`, `backend/src/routes/admin.routes.ts` (tor-review, tor-checks), `backend/src/routes/tor.routes.ts` (corrections)

## Purpose

The AI can misread a scan, and government sources can contradict each other. This feature lets **people check and fix the data** without hiding problems, and keeps a history of every change. It has three parts:

| Part | Who | What |
|---|---|---|
| **User correction** | User | Report which field was read wrong and what the right value is |
| **TOR review** | Admin | See the fields the AI was unsure about, fix them like a form, and confirm the record |
| **Data checks** | System + Admin | The system finds where egp2, the e-GP announcement and the AI output disagree; an admin checks and closes the item |

UI status: all three have APIs, but the frontend has no screens for them yet.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])
    Admin(["👤 Admin"])
    Op(["⚙️ Operator"])

    subgraph F7["F7 Data Quality Review"]
        UC1(["Report a correction"])
        UC2(["View review queue"])
        UC3(["Fix and verify a TOR"])
        UC5(["View conflict queue"])
        UC6(["Close a conflict"])
        UC7(["Recompute data checks"])
    end

    User --- UC1
    Admin --- UC2
    Admin --- UC3
    Admin --- UC5
    Admin --- UC6
    Op --- UC7
```

*Fix and verify* **includes** *Recompute data checks* for that record and can be **extended** by a dry run (`dryRun: true`) that validates without saving.

## API

| Method | Path | Access | Body / Query | Description |
|---|---|---|---|---|
| POST | `/api/tor/:id/corrections` | Sign-in | `{ fieldPath, correctedValue }` | Create a `UserCorrection` with status `pending` (201) |
| GET | `/api/admin/tor-review` | Admin | `status` = `pending` (default) \| `verified` \| `outdated` \| `all`, `page`, `limit` | Queue of TORs with `needsReview` |
| GET | `/api/admin/tor-review/:id` | Admin | — | Fields to check, with reason and page number |
| PUT | `/api/admin/tor-review/:id` | Admin | `{ changes, note?, verify? = true, dryRun? }` | Apply fixes and verify |
| GET | `/api/admin/tor-checks` | Admin | `page`, `limit` | TORs with `dataChecks.needsCheck = true` |
| PATCH | `/api/admin/tor-checks/:id` | Admin | `{ note? }` | Mark the current conflicts as checked |

Fields an admin may edit (`EDITABLE_FIELDS`): `title`, `agencyName`, `budget`, `medianPrice`, `workType`, `scopeOfWork`, `summary`, `qualifications`, `evaluationCriteria`, `warrantyMonths`, `contractDurationDays`, `submissionDate`, `documentConflicts`.

### Example

```http
PUT /api/admin/tor-review/665f...
Content-Type: application/json

{
  "changes": { "medianPrice": 4850000, "warrantyMonths": 12 },
  "note": "Checked against TOR page 3",
  "dryRun": true
}
```

## Sequence diagrams

### Admin reviews AI output

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant R as AdminRoutes
    participant TR as TorReview
    participant DC as DataChecks
    participant DB as MongoDB

    A->>R: GET /api/admin/tor-review?status=pending
    R->>DB: find(needsReviewFilter(AI_CONFIDENCE_THRESHOLD))
    loop Each record
        R->>TR: uncertainItems(record, threshold)
        TR->>TR: issues with severity = review
        TR->>TR: qualifications, scope, criteria, warranty with confidence below 0.6
    end
    R-->>A: Records + fields to check + sourcePage

    A->>R: PUT /api/admin/tor-review/:id { changes, note, dryRun }
    R->>TR: parseChanges(changes)
    alt Field not in EDITABLE_FIELDS or invalid value
        TR-->>R: ReviewInputError
        R-->>A: 400
    else Valid
        R->>TR: applyChanges(id, changes, reviewer, { note, verify, dryRun })
        TR->>DB: TORRecord.findById
        TR->>TR: Write new values with confidence = 1
        TR->>TR: analyzeRedFlags() again
        TR->>DC: computeDataChecks() again
        alt dryRun
            TR->>TR: validate() only, nothing saved
        else Save
            TR->>DB: save TORRecord, review.status = verified, editedFields
            TR->>DB: UserCorrection.insertMany (one per field, status accepted)
        end
        R-->>A: 200 { ...result, dryRun }
    end
```

### Data checks and closing a conflict

```mermaid
sequenceDiagram
    autonumber
    participant S as extract-tors.ts
    participant DC as DataChecks
    participant DB as torrecords
    actor A as Admin
    participant R as AdminRoutes

    S->>DB: Read every record
    loop Each record
        S->>DC: computeDataChecks(record, now)
        DC->>DC: Compare egp2 phase with the announced bid date
        DC->>DC: Look at price-related extraction issues
        DC-->>S: conflicts + needsCheck (a "check" not in resolvedCodes)
    end
    S->>DB: Bulk update dataChecks

    A->>R: GET /api/admin/tor-checks
    R->>DB: find({ dataChecks.needsCheck: true })
    R-->>A: Records with conflict messages
    A->>A: Verify on e-GP / egp2 manually
    A->>R: PATCH /api/admin/tor-checks/:id { note }
    R->>DB: resolvedCodes += current "check" codes, needsCheck = false
    R-->>A: 200
    Note over S,DB: If a later run finds a code not in resolvedCodes,<br/>needsCheck becomes true again
```

### User reports a correction

```mermaid
sequenceDiagram
    actor U as User
    participant R as POST /api/tor/:id/corrections
    participant DB as MongoDB
    U->>R: { fieldPath, correctedValue }
    R->>DB: TORRecord.findById
    alt Not found
        R-->>U: 404
    else fieldPath or correctedValue missing
        R-->>U: 400
    else
        R->>R: Read originalValue at fieldPath
        R->>DB: UserCorrection.create(status = pending)
        R-->>U: 201
    end
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class AdminRoutes {
        <<router>>
        +GET /tor-review
        +GET /tor-review/:id
        +PUT /tor-review/:id
        +GET /tor-checks
        +PATCH /tor-checks/:id
    }
    class TorRoutes {
        <<router>>
        +POST /:id/corrections
    }
    class TorReview {
        <<service>>
        +EDITABLE_FIELDS
        +uncertainItems(record, threshold) UncertainItem[]
        +needsReviewFilter(threshold)
        +parseChanges(body) ReviewChanges
        +applyChanges(id, changes, reviewer, opts)
    }
    class UncertainItem {
        <<interface>>
        +field string
        +label string
        +value
        +confidence number
        +sourcePage number
        +reason string
    }
    class ReviewInputError {
        <<class>>
    }
    class RedFlagAnalyzer {
        <<service · F4>>
        +analyzeRedFlags()
    }
    class DataChecksService {
        <<service>>
        +computeDataChecks(record, now) DataChecks
        +bidWindow(closesAt, now)
    }
    class DataChecks {
        <<interface>>
        +conflicts DataConflict[]
        +needsCheck boolean
        +checkedAt Date
        +resolvedCodes string[]
        +resolvedBy string
        +resolvedNote string
    }
    class DataConflict {
        <<interface>>
        +code ConflictCode
        +severity info|check
        +message string
    }
    class TORRecord {
        <<model>>
    }
    class UserCorrection {
        <<model>>
    }

    AdminRoutes ..> TorReview
    TorRoutes ..> UserCorrection
    TorReview ..> UncertainItem
    TorReview ..> ReviewInputError : throws
    TorReview ..> RedFlagAnalyzer
    TorReview ..> DataChecksService
    TorReview ..> TORRecord
    TorReview ..> UserCorrection
    DataChecksService ..> DataChecks
    DataChecks *-- DataConflict
```

`ReviewInputError` extends `Error`.

## State diagrams

### TOR `review.status`

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> pending : AI sets needsReview
    pending --> verified : admin saves
    verified --> outdated : F4 re-reads TOR
    outdated --> verified : admin re-checks
```

`pending` here means the record has no `review` yet; it is the API filter value. *outdated* happens when F4 reads a changed TOR again and overwrites the admin's edits; the old edits stay in `usercorrections`.

### `UserCorrection.status`

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> pending : user report
    [*] --> accepted : admin review
    pending --> accepted : no API yet
    pending --> rejected : no API yet
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USERS ||--o{ USERCORRECTIONS : "userId / reviewedBy"
    USERCORRECTIONS }o--|| TORRECORDS : "torRecordId"
    TORRECORDS ||--o| DATA_CHECKS : "dataChecks"
    TORRECORDS ||--o| REVIEW : "review"

    USERS {
        ObjectId _id PK
    }
    USERCORRECTIONS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId torRecordId FK
        string fieldPath
        mixed originalValue
        mixed correctedValue
        string status "pending | accepted | rejected"
        ObjectId reviewedBy FK
        date reviewedAt
    }
    TORRECORDS {
        ObjectId _id PK
        object extraction "needsReview, issues"
    }
    DATA_CHECKS {
        array conflicts
        boolean needsCheck
        date checkedAt
        array resolvedCodes
        string resolvedBy
        date resolvedAt
        string resolvedNote
    }
    REVIEW {
        string status "verified | outdated"
        string reviewedBy
        date reviewedAt
        string note
        array editedFields
    }
```

## Conflict types (`DataConflict.code`)

| Code | Severity | Condition |
|---|---|---|
| `bids_closed_still_open` | info (shown to users only) | egp2 still says open, but the bid date has passed (normal: 39 of 42 open projects on the first run) |
| `hearing_but_announced` | check | egp2 says public hearing, but an invitation already set a bid date |
| `awarded_before_bid_day` | check | egp2 says awarded, but the bid date has not arrived |
| `price_mismatch` | check / info | Price read by the AI disagrees with egp2 (review = check, corrected = info) |
| `extraction_review` | check | Other extraction issues that need a person |

Principle: conflicts are **never resolved silently**. Users are told the data "may need checking", and important ones go to the admin queue.

## Findings

| Issue | Impact |
|---|---|
| No API for an admin to accept or reject a user's `UserCorrection` | User reports stay `pending` forever |
| A user correction's `fieldPath` is not validated against editable fields | Users can submit any path |
| No admin screens for tor-review / tor-checks | The API must be called directly |
