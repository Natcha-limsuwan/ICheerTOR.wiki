# System Overview (Blueprint)

> Status: **design draft** — written before implementation. Names and fields are proposals and may change during development.

## 1. Problem

Software procurement by the Bangkok Metropolitan Administration (BMA) is published across several government systems (e-GP and BMA's egp2). TOR documents are long, often scanned PDFs. Small software companies find it hard to:

- discover relevant projects in time, and
- tell quickly whether they qualify to bid.

## 2. Goal

Build a platform that:

1. **Collects** new procurement announcements automatically and keeps only software work.
2. **Reads** each TOR with AI and stores the key facts in a structured form.
3. **Lets users** search, read summaries, check eligibility against their company profile, and follow projects.
4. **Lets admins** check data quality and manage users.

## 3. Actors

| Actor | Description |
|---|---|
| Guest | Not signed in; can only sign in |
| User | A software company looking for projects |
| Admin | Manages users and reviews data quality |
| Developer | Admin with full role control |
| Pipeline (scheduler) | Background jobs that collect and read TORs |

## 4. Features

| # | Feature | Main actor | One-line goal |
|---|---|---|---|
| F1 | [Authentication & Roles](F1-Authentication-and-Roles) | Everyone | Sign in with Google, role-based access |
| F2 | [TOR Search & Detail](F2-TOR-Search-and-Detail) | User | Find and understand projects |
| F3 | [Data Ingestion](F3-Data-Ingestion) | Pipeline | Bring new announcements into the system |
| F4 | [AI Extraction](F4-AI-Extraction) | Pipeline | Turn TOR documents into structured data |
| F5 | [Vendor Profile & Matching](F5-Vendor-Profile-and-Matching) | User | "Can my company bid on this?" |
| F6 | [Bookmarks & Notifications](F6-Bookmarks-and-Notifications) | User | Follow projects and get alerted |
| F7 | [Data Quality Review](F7-Data-Quality-Review) | Admin | Catch and fix wrong data |
| F8 | [Admin & Monitoring](F8-Admin-and-Monitoring) | Admin | Manage users, watch the pipeline |
| F9 | [PDPA](F9-PDPA) | User | Consent, export and delete personal data |

## 5. How data will flow

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TB
    SRC["Government sources<br/>e-GP · egp2"] --> F3["F3 Ingestion<br/>collect + filter"]
    F3 --> P[("TOR<br/>pending")]
    P --> F4["F4 AI Extraction<br/>read + validate"]
    F4 --> C[("TOR<br/>ready")]
    C --> API["REST API"]
    API --> U["User features<br/>F1 F2 F5 F6 F9"]
    API --> A["Admin features<br/>F7 F8"]
```

## 6. Proposed architecture

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    B["Browser"] --> FE["Frontend<br/>Next.js"]
    FE -->|"REST + JWT"| BE["Backend API<br/>Express + TypeScript"]
    BE --> DB[("MongoDB")]
    BE --> G["Google OAuth"]

    GOV["e-GP / egp2"] --> JOBS["Pipeline jobs<br/>(scripts / scheduler)"]
    AI["Vertex AI<br/>Gemini"] <--> JOBS
    JOBS --> DB
```

**Key decisions**

- The API **never calls the AI directly**. Reading a TOR is slow and costs money, so it runs as a background job and the API only reads stored results.
- One shared database; the web app and the pipeline are separate processes.
- Everything runs in Docker Compose (frontend, backend, mongo, tools).

### Proposed stack

| Layer | Choice |
|---|---|
| Frontend | Next.js + MUI + Tailwind |
| Backend | Node.js + Express + TypeScript |
| Auth | Google OAuth 2.0 + JWT |
| Database | MongoDB + Mongoose |
| AI | Google Vertex AI (Gemini) |
| Email | SMTP (Nodemailer) |
| CI/CD | GitHub Actions + Docker |

## 7. Backend layering

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TB
    R["routes<br/>HTTP endpoints"] --> M["middleware<br/>auth, roles"]
    R --> S["services<br/>business logic"]
    J["jobs / scripts"] --> S
    S --> MO["models<br/>Mongoose schemas"]
    MO --> DB[("MongoDB")]
```

Rule: routes stay thin, logic lives in services, only models touch the database.

## 8. Core domain (draft)

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction LR
    class User
    class VendorProfile
    class TOR
    class Qualification
    class RedFlag
    class Bookmark
    class Notification
    class MatchResult {
        <<computed>>
    }

    User "1" --> "0..1" VendorProfile
    User "1" --> "*" Bookmark
    User "1" --> "*" Notification
    Bookmark "*" --> "1" TOR
    TOR "1" *-- "*" Qualification
    TOR "1" *-- "*" RedFlag
    VendorProfile ..> MatchResult
    Qualification ..> MatchResult
```

`MatchResult` is computed on demand, not stored.

## 9. Data model (ER, draft)

Planned MongoDB collections and how they relate. Only key fields are shown; each feature page lists the fields it needs.

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o| VENDOR_PROFILE : owns
    USER ||--o{ BOOKMARK : saves
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ CORRECTION : submits
    USER ||--o{ CONSENT : gives
    USER ||--o{ AUDIT_LOG : "acts in"

    BOOKMARK }o--|| TOR : refers
    NOTIFICATION }o--o| TOR : about
    CORRECTION }o--|| TOR : fixes
    RSS_CANDIDATE |o--o| TOR : becomes

    USER {
        ObjectId _id PK
        string googleId UK
        string email UK
        string role
        string status
    }
    VENDOR_PROFILE {
        ObjectId _id PK
        ObjectId userId FK
        string companyName
        number registeredCapital
        array pastContracts "embedded"
    }
    TOR {
        ObjectId _id PK
        string projectNumber UK
        string title
        string phase
        string status
        date deadline
        object parsedData "embedded: qualifications"
        array redFlags "embedded"
    }
    BOOKMARK {
        ObjectId userId FK
        ObjectId torId FK
    }
    NOTIFICATION {
        ObjectId userId FK
        ObjectId torId FK
        string type
        date readAt
    }
    CORRECTION {
        ObjectId userId FK
        ObjectId torId FK
        string field
        string status
    }
    CONSENT {
        ObjectId userId FK
        string purpose
        boolean granted
    }
    AUDIT_LOG {
        ObjectId adminId FK
        ObjectId targetUserId FK
        string action
    }
    RSS_CANDIDATE {
        string projectNumber UK
        string state
    }
```

| Collection | Owner feature | Notes |
|---|---|---|
| `users` | F1 | One per Google account |
| `vendor_profiles` | F5 | Past contracts embedded |
| `tors` | F3 creates, F4 fills, F7 corrects | Qualifications and red flags embedded |
| `rss_candidates` | F3 | Items seen in the RSS feed |
| `bookmarks`, `notifications` | F6 | Unique per user + TOR |
| `corrections` | F7 | History of every fix |
| `audit_logs` | F8 | Admin actions |
| `consents` | F9 | Append-only |

**Embed vs reference:** data read together with its parent and owned by it is embedded (qualifications in a TOR, past contracts in a profile). Data that grows per user or per TOR is its own collection (bookmarks, notifications, corrections).

## 10. Two states on every TOR

A TOR moves through two independent state machines at the same time:

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    state TOR {
        state "Procurement phase" as Phase {
            direction LR
            [*] --> public_hearing
            public_hearing --> bidding
            bidding --> awarded
            bidding --> cancelled
        }
        --
        state "AI processing" as Proc {
            direction LR
            [*] --> pending
            pending --> processing
            processing --> completed
            processing --> failed
            failed --> pending
        }
    }
```

- **Phase** comes from government data (F3).
- **Processing status** is owned by the pipeline (F4).

## 11. API conventions

- Base path `/api`; every route except sign-in requires `Authorization: Bearer <JWT>`.
- Success: `{ data, meta? }` · Error: `{ error: { code, message } }`
- Lists use `page` and `limit`.

## 12. Non-functional goals

| Goal | Target |
|---|---|
| Freshness | New announcements appear within ~15 minutes in office hours |
| Correctness | Never show a closed project as open |
| Cost | AI reads each TOR once; re-read only if the file changes |
| Privacy | Store minimal personal data; follow PDPA |
| Transparency | Show users when data may need checking |
