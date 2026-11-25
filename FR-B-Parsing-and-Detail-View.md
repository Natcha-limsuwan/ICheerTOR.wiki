# FR-B · LLM-Powered TOR Parsing & Detail View

> [← Overview](Overview) · Status: design draft

| Traces to | |
|---|---|
| Requirement | **FR-B** |
| Feature | Features-B: LLM-Powered TOR Parsing & Detail View |
| Use case | UC-02 View TOR Details |
| User story | US-1 |
| NFRs | NFR-P1, NFR-P2, NFR-P3, NFR-A1, NFR-LO1 |
| Other SRS refs | §8.1 Open Issue #1 (LLM provider), §8.2 Assumption #2 (confidence + corrections) |

## Requirement

> **FR-B** — Parse scraped TOR documents using an external LLM API into standardized fields: Scope of Work, Qualifications, Median Price, and Evaluation Criteria, with a confidence score per field. *(SRS §6.1)*

### Breakdown

| Clause | Text | Covered by |
|---|---|---|
| FR-B.1 | Parse scraped TOR documents using an external LLM API | [B.1](#b1-document-preparation), [B.2](#b2-llm-extraction) |
| FR-B.2 | Standardized fields: Scope of Work, Qualifications, Median Price, Evaluation Criteria | [B.2](#b2-llm-extraction), [B.4](#b4-tor-detail-view) |
| FR-B.3 | Confidence score per field | [B.2](#b2-llm-extraction), [B.3](#b3-validation), [B.4](#b4-tor-detail-view) |
| UC-02 A1 | Low confidence / incomplete → notice + raw source link | [B.4](#b4-tor-detail-view) |
| §8.2 Assumption #2 | Allow corrections | [B.5](#b5-correction-and-review) |

## Use case

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Team(["👤 Software Team"])
    Admin(["👤 Administrator"])
    Job(["⚙️ Scheduler"])

    subgraph FRB["FR-B Parsing & Detail View"]
        UC2(["UC-02 View TOR details"])
        COR(["B.5 Correct a field"])
        PAR(["B.1–B.3 Parse TOR"])
    end

    LLM[["External LLM"]]

    Team --- UC2
    Team --- COR
    Admin --- COR
    Job --- PAR
    PAR --- LLM
```

## Sub-features

### B.1 Document preparation

**Satisfies:** FR-B.1 · NFR-P2

| Document | How it is read |
|---|---|
| TOR (usually scanned) | Sent to the LLM as a PDF |
| Bidding document (e-GP form, has text) | Text extracted; key sections sent to the LLM; fixed fields read by code |
| Announcement (e-GP form, has text) | Text extracted; dates and prices read by code only |

Parsing starts as soon as A.1 marks a TOR `pending` (NFR-P2).

### B.2 LLM extraction

**Satisfies:** FR-B.1 · FR-B.2 · FR-B.3 · NFR-P3

```text
job parse(limit):
    queue = TORs where parseStatus = "pending", public hearing first
    for tor in queue[:limit]:
        if not lock(tor): continue                 # two jobs never pay for one TOR
        docs   = prepare(tor)                      # B.1
        result = llm(docs, schema)                 # ONE call
            # each field = { value, confidence 0..1, sourcePage }
        result = validate(result, docs)            # B.3
        save result; parseStatus = "parsed"
    on error: retry up to 3 times, then "failed"
    on repeated LLM errors: circuit breaker stops the run
```

### B.3 Validation

**Satisfies:** FR-B.3

```text
validate(result, docs):
    if a form field was read by code → code wins, confidence = 1
    if digits ≠ amount in Thai words  → trust the words
    if price ≠ source price           → keep source, lower confidence
    if confidence < 0.6               → needsReview = true   # goes to B.5
```

### B.4 TOR detail view

**Satisfies:** FR-B.2 · FR-B.3 · UC-02 · UC-02 A1 · NFR-P1 · NFR-LO1

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/tor/:id` | Parsed fields with confidence, key dates, red flags (FR-D) |

- Four standard fields in fixed order: Scope of Work, Qualifications, Median Price, Evaluation Criteria.
- Each field shows a confidence badge; below 0.6 shows "may need checking".
- Not yet parsed → loading / "processing" indicator (NFR-P1).
- Low confidence or failed → notice + link to the original announcement (S.4).
- Next steps on the page: **Check match** (FR-C) and **Red flags** (FR-D).

### B.5 Correction and review

**Satisfies:** SRS §8.2 Assumption #2 mitigation ("allow corrections")

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/tor/:id/corrections` | User reports a wrong field |
| GET | `/api/admin/review` | Admin queue: `needsReview` TORs + user reports |
| PUT | `/api/admin/review/:id` | Admin fixes fields, confidence → 1, red flags recomputed |

Every fix is stored as a correction (old value, new value, who, when).

## Sequence — parse, then UC-02

```mermaid
sequenceDiagram
    actor U as Software Team
    participant API as Backend
    participant DB as MongoDB
    participant J as Parse job
    participant LLM as External LLM

    J->>DB: Lock next pending TOR
    J->>LLM: TOR PDF + bidding doc sections
    LLM-->>J: Fields + confidence
    J->>J: Validate (code)
    J->>DB: Save, parseStatus = parsed
    U->>API: GET /api/tor/:id
    API->>DB: find TOR
    API-->>U: Four fields + confidence + flags
```

## State — parse status

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> pending : A.1 ingest
    pending --> processing : lock
    processing --> parsed : success
    processing --> skipped : no TOR in documents
    processing --> pending : retry
    processing --> failed : 3 attempts
    failed --> pending : manual retry
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    TOR ||--|| PARSED_FIELDS : has
    PARSED_FIELDS ||--o{ QUALIFICATION : lists
    TOR ||--o{ CORRECTION : "fixed by"
    TOR {
        string parseStatus
        number attempts
        boolean needsReview
    }
    PARSED_FIELDS {
        object scopeOfWork "value, confidence"
        object medianPrice "value, confidence"
        object evaluationCriteria "value, confidence"
    }
    QUALIFICATION {
        string text
        string type
        number minValue
        boolean mandatory
        number confidence
    }
    CORRECTION {
        string field
        mixed oldValue
        mixed newValue
        string status
    }
```

## Design decisions

| Decision | Traces to |
|---|---|
| LLM runs in background jobs only | NFR-P2, NFR-P3 |
| One LLM call per TOR; all checks after that are code | FR-B.1, cost |
| Code beats LLM for fixed e-GP form fields | FR-B.3 |
| Low-confidence data is shown with a notice, not hidden | UC-02 A1 |

## Open questions

- SRS Open Issue #1: final LLM provider and model for Thai scans.
- How to measure accuracy (proposal: a small hand-labelled gold set).
