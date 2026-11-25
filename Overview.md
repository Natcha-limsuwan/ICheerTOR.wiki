# System Overview

> Status: **design draft** · Based on **SRS v1.2 (condensed)** · Every design element traces to an SRS ID — see the [Traceability Matrix](Traceability-Matrix).

## 1. Problem

Software procurement by the Bangkok Metropolitan Administration (BMA) is published on e-GP. TORs are long, often scanned PDFs. Software teams struggle to find relevant projects in time, judge whether they qualify, and spot unfair terms while they can still comment.

## 2. Core requirements

The SRS defines **four core functional requirements**. Each one is a wiki page, split into sub-features (A.1, A.2 …) that the design and the tracking board refer to.

| FR | Requirement (SRS §6.1, short) | Use case | User story | Wiki page | Sub-features |
|---|---|---|---|---|---|
| **FR-A** | Search, filter and sort ingested TOR listings | UC-01 | US-2 | [FR-A Discovery & Search](FR-A-Discovery-and-Search) | A.1 – A.5 |
| **FR-B** | Parse TORs with an LLM into standard fields with a confidence score | UC-02 | US-1 | [FR-B Parsing & Detail View](FR-B-Parsing-and-Detail-View) | B.1 – B.5 |
| **FR-C** | Match company profile against TOR qualifications, show failing criteria | UC-03 | US-5 | [FR-C Qualification Matching](FR-C-Qualification-Matching) | C.1 – C.4 |
| **FR-D** | Flag clauses in public hearing with a reason and recommended action | UC-04 | US-19 | [FR-D Red-Flag Detection](FR-D-Red-Flag-Detection) | D.1 – D.4 |

**Supporting functions** (SRS §4.2) have no FR of their own; they trace to NFRs instead and live on [Supporting Functions](Supporting-Functions) (S.1 – S.6).

## 3. Scope (SRS §1.2)

| In scope | Out of scope |
|---|---|
| Scraping software-related TORs from BMA / e-GP | Bid submission or any payment |
| LLM parsing into structured fields | Vendor–agency negotiation |
| Company profile + qualification matching | Storing submitted bid documents |
| Red-flag detection in the public-hearing phase | Legal advice or outcome guarantees |
| Search, filter, comparison | Non-software procurement |
| Bookmarks and deadline tracking | Native mobile apps (web only for MVP) |
| Source links and official-portal hand-off | |
| PDPA self-service | |

## 4. Actors (SRS §2.2)

| Actor | Uses |
|---|---|
| Software Team (primary user) | FR-A, FR-B, FR-C, FR-D, S.1–S.4, S.6 |
| System Administrator | S.5, review queue in B.5 |
| Platform / Product Owner | Usage and health views in S.5 |
| Scheduler (system) | A.1 ingestion, B.1–B.3 parsing |

## 5. Core loop

The SRS core loop is **search → view → check match → check red flags → act** (§5.1). Each step is one FR:

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    A["Search<br/>FR-A · UC-01"] --> B["View detail<br/>FR-B · UC-02"]
    B --> C["Check match<br/>FR-C · UC-03"]
    B --> D["Check red flags<br/>FR-D · UC-04"]
    C --> E["Act<br/>bookmark / go to portal<br/>S.3 · S.4"]
    D --> E
```

## 6. How data flows

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TB
    SRC["e-GP / BMA portals"] --> A1["A.1 Ingestion<br/>scrape + filter + phase"]
    A1 --> P[("TOR · pending")]
    P --> B["B.1–B.3 Parsing<br/>LLM + validation"]
    B --> DR["D.2 Red-flag rules"]
    DR --> R[("TOR · parsed")]
    R --> API["REST API"]
    API --> FA["FR-A list"] & FB["FR-B detail"] & FC["FR-C match"] & FD["FR-D flags"]
```

## 7. Architecture

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Browser["Browser"] --> FE["Frontend<br/>Next.js"]
    FE -->|"REST + JWT"| BE["Backend API<br/>Express + TypeScript"]
    BE --> DB[("MongoDB")]
    BE --> G["Google OAuth"]

    GOV["e-GP / BMA"] --> JOBS["Pipeline jobs<br/>scrape + parse"]
    AI["External LLM<br/>Vertex AI"] <--> JOBS
    JOBS --> DB
```

| Decision | Why | Traces to |
|---|---|---|
| Parsing runs in background jobs, never inside an API request | LLM calls are slow and paid | NFR-P2, NFR-P3 |
| MongoDB status field + lock acts as the job queue | Small volume, no extra broker | NFR-P3, NFR-SC1 |
| One scraper adapter per source | Add a portal without touching core logic | NFR-M1 |
| Rate-limited, robots.txt-aware scraping | Legal compliance | NFR-LG1 |
| Google OAuth + JWT on every user route | Authentication before user data | NFR-S1 |
| HTTPS everywhere | Data in transit | NFR-S3 |

### Backend layers

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart TB
    R["routes<br/>HTTP endpoints"] --> M["middleware<br/>auth · ownership · consent"]
    R --> S["services<br/>search · parse · match · rules"]
    J["pipeline jobs"] --> S
    S --> MO["models"]
    MO --> DB[("MongoDB")]
```

## 8. Data model (draft)

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o| COMPANY_PROFILE : owns
    USER ||--o{ BOOKMARK : saves
    USER ||--o{ CONSENT : gives
    BOOKMARK }o--|| TOR : refers
    TOR ||--|| PARSED_FIELDS : has
    PARSED_FIELDS ||--o{ QUALIFICATION : lists
    TOR ||--o{ RED_FLAG : has
    TOR ||--o{ CORRECTION : "fixed by"

    USER {
        ObjectId _id PK
        string googleId UK
        string role
    }
    COMPANY_PROFILE {
        ObjectId userId FK
        number registeredCapital
        array pastContracts
    }
    TOR {
        ObjectId _id PK
        string projectNumber UK
        string phase
        string parseStatus
        date deadline
    }
    PARSED_FIELDS {
        object scopeOfWork "value + confidence"
        object medianPrice "value + confidence"
        object evaluationCriteria "value + confidence"
    }
    QUALIFICATION {
        string text
        string type
        number minValue
        number confidence
    }
    RED_FLAG {
        string ruleId
        string reason
        string recommendedAction
    }
```

| Collection / part | Serves |
|---|---|
| `tors` (+ embedded parsed fields, qualifications, red flags) | FR-A, FR-B, FR-C, FR-D |
| `company_profiles` | FR-C via S.2 |
| `corrections` | FR-B (B.5) |
| `bookmarks` | S.3 |
| `users`, `consents`, `access_logs` | S.1, S.6 |

## 9. Two states on every TOR

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    state TOR {
        state "Procurement phase (A.1)" as Phase {
            direction LR
            [*] --> public_hearing
            public_hearing --> bidding
            bidding --> awarded
            bidding --> cancelled
        }
        --
        state "Parse status (B.2)" as Proc {
            direction LR
            [*] --> pending
            pending --> processing
            processing --> parsed
            processing --> failed
            failed --> pending
        }
    }
```

`public_hearing` is the gate for FR-D. `parsed` is the gate for FR-B detail, FR-C and FR-D.

## 10. API conventions

- Base path `/api`; every user route requires `Authorization: Bearer <JWT>` (NFR-S1).
- Success `{ data, meta? }` · Error `{ error: { code, message } }`.
- Users can read or change only records they own (NFR-S2).
