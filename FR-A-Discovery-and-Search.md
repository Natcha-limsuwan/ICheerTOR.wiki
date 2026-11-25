# FR-A · TOR Discovery & Search

> [← Overview](Overview) · Status: design draft

| Traces to | |
|---|---|
| Requirement | **FR-A** |
| Feature | Features-A: TOR Discovery & Search |
| Use case | UC-01 Search and Filter TOR Opportunities |
| User story | US-2 |
| NFRs | NFR-M1, NFR-LG1, NFR-LO1, NFR-P3, NFR-SC1, NFR-U1 |

## Requirement

> **FR-A** — Search, filter, and sort ingested TOR listings by agency, budget/median price, tech stack, posting date, and eligibility status. *(SRS §6.1)*

### Breakdown

Clause IDs below are wiki-level splits of the one SRS sentence, so each piece can be traced to a sub-feature.

| Clause | Text | Covered by |
|---|---|---|
| FR-A.1 | *Ingested* TOR listings, kept fresh by automated scraping (Features-A) | [A.1](#a1-tor-ingestion) |
| FR-A.2 | Search listings | [A.2](#a2-search-filter-and-sort) |
| FR-A.3 | Filter by agency, budget / median price, tech stack, posting date | [A.2](#a2-search-filter-and-sort) |
| FR-A.4 | Filter by eligibility status | [A.3](#a3-eligibility-filter) → uses FR-C |
| FR-A.5 | Sort listings | [A.2](#a2-search-filter-and-sort) |
| UC-01 step 3 | Show match score and deadline per listing | [A.4](#a4-result-list-and-empty-state) |
| UC-01 A1 | No results → empty state with suggestions | [A.4](#a4-result-list-and-empty-state) |

## Use case

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Team(["👤 Software Team"])
    Job(["⚙️ Scheduler"])

    subgraph FRA["FR-A Discovery & Search"]
        UC1(["UC-01 Search and filter<br/>TOR opportunities"])
        ING(["A.1 Ingest new TORs"])
    end

    Portal[["e-GP / BMA portals"]]

    Team --- UC1
    Job --- ING
    ING --- Portal
```

## Sub-features

### A.1 TOR ingestion

**Satisfies:** FR-A.1 · NFR-M1 · NFR-LG1

Scheduled jobs pull new announcements and create a TOR record in `pending` state for FR-B.

```text
job ingest(source):                       # one adapter per source (NFR-M1)
    items = source.fetch()                # respects robots.txt + rate limit (NFR-LG1)
    for item in items not seen before:
        if not is_software(item.title): continue
        phase = decide_phase(item)        # public_hearing | bidding | awarded | cancelled
        upsert TOR by projectNumber:      # one record per project, no duplicates
            title, agency, budget, postingDate, deadline, phase
            parseStatus = "pending"       # hands over to FR-B

decide_phase(item):
    unknown status → treat as closed      # never show a closed project as open
```

### A.2 Search, filter and sort

**Satisfies:** FR-A.2 · FR-A.3 · FR-A.5 · NFR-LO1

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/tor` | `q`, `agency`, `budgetMin`, `budgetMax`, `techStack`, `postedFrom`, `postedTo`, `eligibility`, `sort`, `page` |

```text
GET /api/tor:
    filter = { parseStatus: "parsed" }
    if q:          filter.text = escape(q)              # never run user input as regex
    if agency:     filter.agency = agency
    if budget:     filter.medianPrice in [min, max]
    if techStack:  filter.techStack contains techStack
    if posted:     filter.postingDate in [from, to]
    rows = find(filter).sort(sort).page(page)
    return rows with summary fields only
```

Dates show in the Buddhist Era and prices in ฿ (NFR-LO1).

### A.3 Eligibility filter

**Satisfies:** FR-A.4 · depends on [C.4](FR-C-Qualification-Matching#c4-fit-score-for-the-list)

```text
if eligibility filter set:
    for row in page: row.match = match(user.profile, row.qualifications)   # FR-C
    keep rows where row.match.status == requested status
```

Without a company profile the filter is disabled and the UI links to profile setup (S.2).

### A.4 Result list and empty state

**Satisfies:** UC-01 step 3, UC-01 A1 · NFR-U1

- Card: title, agency, median price, deadline, open/closed badge, match score (from C.4).
- Open/closed is computed from the deadline at request time, never stored.
- No results → "No matching TORs" + suggestions (clear a filter, widen budget).

### A.5 Side-by-side comparison

**Satisfies:** SRS §1.2 scope only — **no FR covers it** (see [gaps](Traceability-Matrix#4-gaps))

`/compare?ids=a,b,c` shows up to three TORs' parsed fields in columns.

## Sequence — UC-01

```mermaid
sequenceDiagram
    actor U as Software Team
    participant FE as Frontend
    participant API as Backend
    participant M as Matcher (FR-C)
    participant DB as MongoDB

    U->>FE: Enter keyword + filters
    FE->>API: GET /api/tor?q=...&eligibility=eligible
    API->>DB: find(filter)
    DB-->>API: TOR rows
    API->>M: match(profile, row) per row
    M-->>API: status + score
    API-->>FE: Listings with score and deadline
    U->>FE: Select a listing → UC-02 (FR-B)
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    SOURCE ||--o{ TOR : feeds
    TOR {
        string projectNumber UK
        string title
        string agency
        number medianPrice
        array techStack
        date postingDate
        date deadline
        string phase
        string parseStatus
    }
    SOURCE {
        string name "e-GP RSS, egp2"
        string adapter
        date lastSuccessAt
    }
```

## Design decisions

| Decision | Traces to |
|---|---|
| One adapter per portal behind a common interface | NFR-M1 |
| Upsert by e-GP project number, so sources merge into one record | FR-A.1 |
| Unknown procurement status is shown as closed | FR-A.1, UC-01 |
| List returns only summary fields | NFR-P3, NFR-SC1 |

## Open questions

- Poll interval that never misses RSS items (the feed shows only the latest ~20).
- SRS Open Issue #2: legal review of portal terms of use.
