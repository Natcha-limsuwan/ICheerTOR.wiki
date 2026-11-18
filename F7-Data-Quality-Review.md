# F7 · Data Quality Review

> [← System Overview](Overview) · Status: design draft

## Goal

AI can misread scans, and government sources can disagree. Give people a way to **catch and fix wrong data**, while keeping a history of every change.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])
    Admin(["👤 Admin"])

    subgraph F7["F7 Data Quality Review"]
        UC1(["Report a wrong value"])
        UC2(["View review queue"])
        UC3(["Fix and verify a TOR"])
        UC4(["Resolve source conflict"])
    end

    User --- UC1
    Admin --- UC2
    Admin --- UC3
    Admin --- UC4
```

## API sketch

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/tor/:id/corrections` | User reports a value |
| GET | `/api/admin/review` | TORs marked `needsReview` |
| PUT | `/api/admin/review/:id` | Admin fixes fields and verifies |
| GET | `/api/admin/conflicts` | TORs where sources disagree |
| PATCH | `/api/admin/conflicts/:id` | Mark as checked |

## Flow

```text
review queue = TORs where needsReview = true and not verified

PUT /api/admin/review/:id { changes }:
    for field, value in changes:
        if field not editable → 400
        save correction(field, old, new, by = admin)
        tor[field] = value; tor[field].confidence = 1
    recompute red flags and conflicts
    tor.review = "verified"

detect_conflicts(tor):          # run after each F3/F4 job
    if egp2 says open but deadline passed → info for users
    if egp2 says awarded before bid day   → needs admin check
    if AI price != egp2 price             → needs admin check
```

```mermaid
sequenceDiagram
    actor A as Admin
    participant API as Backend
    participant DB as MongoDB

    A->>API: GET /api/admin/review
    API-->>A: TORs + uncertain fields
    A->>API: PUT /api/admin/review/:id { changes }
    API->>DB: Save values + correction history
    API->>API: Recompute red flags
    API-->>A: Verified
```

## State

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> needsReview : AI unsure
    needsReview --> verified : admin fixes
    verified --> outdated : TOR re-read
    outdated --> verified : admin re-checks
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    TOR ||--o{ CORRECTION : has
    USER ||--o{ CORRECTION : makes
    CORRECTION {
        string field
        mixed oldValue
        mixed newValue
        string status "pending | accepted | rejected"
    }
```

## Design decisions

- **Don't hide uncertain TORs.** Show them with a "may need checking" note.
- **Never resolve conflicts silently.** Either show users or send to admins.
- **Every fix is logged** as a correction.

## Open questions

- Should user reports go straight into the admin queue, or need votes first?
