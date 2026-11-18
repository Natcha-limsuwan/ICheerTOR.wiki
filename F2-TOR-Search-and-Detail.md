# F2 · TOR Search & Detail

> [← System Overview](Overview) · Status: design draft

## Goal

Let users find software procurement projects, read what the AI extracted, compare a few projects, and open the original documents. This feature **only reads** data that F3/F4 produced.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])

    subgraph F2["F2 TOR Search & Detail"]
        UC1(["Search and filter TORs"])
        UC2(["View TOR detail"])
        UC3(["Compare TORs"])
        UC4(["Open original documents"])
    end

    EGP[["e-GP"]]

    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
    UC4 --- EGP
```

## API sketch

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/tor?q=&agency=&phase=&openOnly=&sort=&page=` | Search list |
| GET | `/api/tor/:id` | Full detail |
| GET | `/api/tor/:id/document` | Link to the document on e-GP |

## Flow

```text
GET /api/tor:
    filter = {}
    if q:          filter.text   = escape(q)        # never run user input as regex
    if agency:     filter.agency = agency
    if phase:      filter.phase  = phase
    if openOnly:   filter.deadline > now
    only show TORs the AI has finished reading (status = completed)

    rows = db.tor.find(filter).sort(sort).page(page)
    for row in rows:
        row.isOpen = row.deadline > now          # computed, not stored
    return rows (summary fields only)

GET /api/tor/:id/document:
    projectId = tor.projectId
    url = ask e-GP for the latest document link
    return url or "not available"
```

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Frontend
    participant API as Backend
    participant DB as MongoDB

    U->>FE: Type keyword + filters
    FE->>API: GET /api/tor?q=...
    API->>DB: find(filter)
    DB-->>API: TORs
    API-->>FE: List
    U->>FE: Open one TOR
    FE->>API: GET /api/tor/:id
    API-->>FE: Summary, qualifications, dates, red flags
```

## Screens (wireframe level)

| Page | Shows |
|---|---|
| `/procurement` | Search box, filters, result cards (title, agency, price, deadline, status badge) |
| `/procurement/[id]` | Summary, scope, qualifications, key dates, red flags, match result (F5), bookmark button (F6) |
| `/compare` | 2–3 TORs side by side |

## Design decisions

- **Never show a closed project as open.** Open/closed is computed from the deadline at request time.
- **Don't store PDFs.** Ask e-GP for the link when the user clicks.
- **List returns only summary fields** to keep the page fast; detail returns everything.

## Open questions

- Should TORs that the AI hasn't read yet appear in the list (marked "processing")?
- Thai full-text search: MongoDB text index or simple escaped regex?
