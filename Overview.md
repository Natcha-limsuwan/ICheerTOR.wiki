# System Overview

This page is the big picture of **I Cheer TOR** on a single page. Read it first, then drill down into each feature page.

## What problem does it solve?

Bangkok Metropolitan Administration (BMA) software procurement announcements are spread across several government systems: e-GP, run by the Comptroller General's Department, and BMA's own egp2. Most Terms of Reference (TOR) documents are scanned PDFs that run to dozens of pages. Small software companies therefore struggle to find relevant projects and to tell whether they even qualify to bid.

I Cheer TOR does four things:

1. **Collects** new announcements from government sites automatically and keeps only software work.
2. **Reads** each TOR with AI and turns it into structured, searchable, comparable data.
3. **Lets users** search, read summaries, check their company against the qualifications, and follow projects.
4. **Lets administrators** check data quality and manage users.

## Features

| # | Feature | Main actor | Summary | UI status |
|---|---|---|---|---|
| F1 | [Authentication & Roles](F1-Authentication-and-Roles) | Everyone | Google sign-in, JWT, three-role model | ✅ Screens built |
| F2 | [TOR Search & Detail](F2-TOR-Search-and-Detail) | User | Search, filter, view details, compare, download documents | ✅ Screens built |
| F3 | [Data Ingestion](F3-Data-Ingestion) | Operator | Pull announcements from the e-GP RSS feed and egp2, filter software work, resolve phase | ⚙️ Scripts |
| F4 | [AI Extraction](F4-AI-Extraction) | Operator | Gemini reads the TOR, code validates numbers and computes red flags | ⚙️ Scripts |
| F5 | [Vendor Profile & Matching](F5-Vendor-Profile-and-Matching) | User | Company profile checked against TOR qualifications | ✅ Screens built |
| F6 | [Bookmarks & Notifications](F6-Bookmarks-and-Notifications) | User | Bookmarks, in-app inbox, email alerts | ✅ Screens built (automatic alerts not wired) |
| F7 | [Data Quality Review](F7-Data-Quality-Review) | User, Admin | Correction reports, admin review of AI output, source-conflict checks | 🟡 API only |
| F8 | [Admin & Monitoring](F8-Admin-and-Monitoring) | Admin, Developer | User status and roles, audit log, pipeline health | 🟡 Users/logs have screens, health is API only |
| F9 | [PDPA](F9-PDPA) | User | Consent, data export, account deletion | 🟡 API only |

## How data flows through the system

A TOR record moves from left to right through the features:

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TB
    subgraph SRC["Government sources"]
        RSS["e-GP RSS feed"]
        EGP2["BMA egp2 API"]
    end

    F3["F3 Data Ingestion<br/>filter software work · resolve phase"]
    P[("TORRecord · pending")]
    ZIP["e-GP document ZIP"]
    F4["F4 AI Extraction<br/>Gemini · validation · red flags"]
    C[("TORRecord · completed")]
    API["Express REST API"]

    subgraph USERS["User features"]
        F1["F1 Sign-in & roles"]
        F2["F2 Search & detail"]
        F5["F5 Profile & matching"]
        F6["F6 Bookmarks & alerts"]
        F9["F9 PDPA"]
    end

    subgraph ADMINS["Admin features"]
        F7["F7 Data quality review"]
        F8["F8 Admin & monitoring"]
    end

    RSS --> F3
    EGP2 --> F3
    F3 --> P
    P --> F4
    ZIP --> F4
    F4 --> C
    C --> API
    API --> F1 & F2 & F5 & F6 & F9
    API --> F7 & F8
```

F7 writes corrections back into the same `TORRecord`, and F8 reads the counters that F3 and F4 leave behind. Those feedback paths are drawn on their own feature pages so this diagram stays one-directional.

## Architecture

The system has two halves that share one database: the web application that serves users, and the data pipeline that fills the database in the background.

**Web application (request path)**

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Browser["Web browser"] --> FE["Frontend<br/>Next.js 16 · MUI · Tailwind<br/>:3000"]
    FE -->|"REST + JWT"| BE["Backend API<br/>Express 5 · TypeScript<br/>:3001"]
    BE --> DB[("MongoDB 7")]
    BE --> GOOGLE["Google OAuth<br/>(sign-in)"]
    BE --> EGPDOC["e-GP documents<br/>(download link on demand)"]
```

**Data pipeline (background scripts in the `tools` container)**

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    EGPRSS["e-GP RSS"] --> RSSS["poll-egp-rss.ts"]
    EGP2["egp2 API"] --> EGP2S["ingest-egp2.ts"]
    EGPDOC["e-GP documents"] --> EXTS["extract-tors.ts"]
    VERTEX["Vertex AI Gemini"] <--> EXTS
    RSSS --> DB[("MongoDB 7")]
    EGP2S --> DB
    EXTS --> DB
    EXTS -.->|"F6 alerts, not wired yet"| SMTP["SMTP"]
```

**Key design rule:** the API never calls Vertex AI. Reading one TOR takes 20–95 seconds and the model quota is small, so all AI work runs in background scripts and the API only reads stored results.

### Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React, MUI v9, Tailwind CSS |
| Backend | Node.js, Express 5, TypeScript |
| Auth | Passport.js (Google OAuth 2.0) + JWT |
| Database | MongoDB 7 + Mongoose |
| AI | Google Vertex AI (Gemini) via `@google/genai` |
| Email | Nodemailer (SMTP) |
| DevOps | Docker Compose, GitHub Actions |

## Use cases at a glance

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Guest(["👤 Guest"])
    User(["👤 User"])
    Admin(["👤 Admin"])
    Dev(["👤 Developer"])
    Op(["⚙️ Operator"])

    subgraph SYS["I Cheer TOR"]
        U1(["F1 Sign in"])
        U2(["F2 Search, view, compare,<br/>download TORs"])
        U5(["F5 Manage profile,<br/>check eligibility"])
        U6(["F6 Bookmarks & notifications"])
        U9(["F9 Consent, export, delete"])
        U7a(["F7 Report a correction"])
        U7b(["F7 Review AI output<br/>and source conflicts"])
        U8a(["F8 Manage users, audit log,<br/>pipeline health"])
        U8b(["F8 Change roles"])
        U3(["F3 Ingest announcements"])
        U4(["F4 Extract with AI"])
    end

    Guest --- U1
    User --- U2
    User --- U5
    User --- U6
    User --- U9
    User --- U7a
    Admin --- U7b
    Admin --- U8a
    Dev --- U8b
    Op --- U3
    Op --- U4
```

Actor inheritance: **Developer** ⊃ **Admin** ⊃ **User**. Each role can do everything the role below it can.

## Domain model at a glance

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class User
    class VendorProfile
    class Bookmark
    class Notification
    class ConsentRecord
    class AdminActionLog
    class UserCorrection
    class TORRecord
    class ParsedData
    class Qualification
    class RedFlag
    class DataChecks
    class MatchResult {
        <<computed>>
    }
    class RssCandidate
    class ExtractionLog

    User "1" --> "0..1" VendorProfile : F5
    User "1" --> "*" Bookmark : F6
    User "1" --> "*" Notification : F6
    User "1" --> "*" ConsentRecord : F9
    User "1" --> "*" AdminActionLog : F8
    User "1" --> "*" UserCorrection : F7

    Bookmark "*" --> "1" TORRecord
    Notification "*" --> "0..1" TORRecord
    UserCorrection "*" --> "1" TORRecord

    TORRecord "1" *-- "1" ParsedData : F4
    TORRecord "1" *-- "*" RedFlag : F4
    TORRecord "1" *-- "0..1" DataChecks : F7
    ParsedData "1" *-- "*" Qualification : F4

    RssCandidate "0..1" --> "0..1" TORRecord : F3
    ExtractionLog "*" --> "1" TORRecord : F4

    VendorProfile ..> MatchResult : F5
    Qualification ..> MatchResult : F5
```

The F-label on each line tells you which feature page explains that relationship in detail.

### MongoDB collections by feature

| Collection | Owned (written) by | Read by |
|---|---|---|
| `users` | F1 | F5, F6, F8, F9 |
| `torrecords` | F3 creates, F4 fills in, F7 corrects | F2, F5, F6 |
| `torsources` | F3 (model exists, not written yet) | F2 |
| `rsscandidates`, `rsspollstates` | F3 | F8 |
| `ingestjobs` | F3 (egp2 ingest) | F8 |
| `extractionlogs` | F4 | F8 |
| `vendorprofiles` | F5 | F6, F9 |
| `bookmarks`, `notifications` | F6 | F9 |
| `usercorrections` | F7 | F9 |
| `adminactionlogs` | F8 | — |
| `consentrecords` | F9 | F1 middleware |

## Code layout

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    subgraph FE["frontend/"]
        PAGES["app/<br/>(auth) (dashboard) (admin)"]
        COMP["components/"]
        LIB["lib/api/client.ts"]
    end

    subgraph BE["backend/"]
        ROUTES["src/routes/"]
        SCRIPTS["scripts/"]
        MW["src/middleware/auth.ts"]
        SVC["src/services/<br/>ai · ingestion · matching<br/>notification · search · pdpa"]
        MODELS["src/db/models/"]
    end

    DB[("MongoDB")]

    PAGES --> LIB
    COMP --> LIB
    LIB -->|HTTP| ROUTES
    ROUTES --> MW
    ROUTES --> SVC
    SCRIPTS --> SVC
    SVC --> MODELS
    MODELS --> DB
```

| Folder | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 |
|---|---|---|---|---|---|---|---|---|---|
| `routes/` | auth | tor | — | — | profile, tor | bookmark, notification | tor, admin | admin | pdpa |
| `services/` | — | search, ingestion/data-checks | ingestion | ai | matching | notification | tor-review, ingestion/data-checks | pipeline-health | pdpa |
| `scripts/` | — | — | poll-egp-rss, ingest-egp2 | extract-tors, eval-prompt | — | test-match-alert, test-email | — | — | — |

## Shared API conventions

- Base URL `http://localhost:3001/api`. Every route except `/auth/google*` and `/health` requires `Authorization: Bearer <JWT>`.
- Success: `{ "data": ..., "meta": { "total", "page", "limit" } }`
- Error: `{ "error": { "code", "message" } }` where `code` is `BAD_REQUEST` (400), `UNAUTHORIZED` (401), `FORBIDDEN` (403), `NOT_FOUND` (404), `CONFLICT` (409) or `INTERNAL_ERROR` (500).
- Paginated lists take `page` and `limit` (max 100).

Legend used on the feature pages: 🌐 public · 🔑 signed in · 🛡️ admin or developer · 🔒 `x-cron-secret` header

## Deployment

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    PUSH["Push / PR"] --> CI["GitHub Actions CI<br/>lint · type check · test<br/>then build"]
    CI -->|develop| STG["Staging<br/>Docker image"]
    CI -->|main| PROD["Production<br/>Docker image"]
    STG --> COMPOSE
    PROD --> COMPOSE

    subgraph COMPOSE["docker-compose.yml"]
        direction TB
        C2["frontend :3000"]
        C1["backend :3001"]
        C3["mongo:7 :27017"]
        C4["tools · profile tools<br/>pipeline scripts"]
    end
```
