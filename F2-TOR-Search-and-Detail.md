# F2 · TOR Search & Detail

> [← System Overview](Overview) · Main code: `backend/src/routes/tor.routes.ts`, `backend/src/services/search/tor-search.ts`, `backend/src/services/ingestion/data-checks.ts`, `backend/src/services/ingestion/egp-document-url.ts`, `frontend/app/(dashboard)/procurement/`, `frontend/app/(dashboard)/compare/`

## Purpose

The feature users touch most. It lets them search software procurement projects, read what the AI extracted from each TOR, compare several projects, and download the original documents from e-GP.

All data shown here comes from [F3 Data Ingestion](F3-Data-Ingestion) and [F4 AI Extraction](F4-AI-Extraction). This feature is **read-only**: it never calls the AI and never writes `torrecords`.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])

    subgraph F2["F2 TOR Search & Detail"]
        UC1(["Search, filter, sort TORs"])
        UC2(["View TOR detail"])
        UC3(["Compare TORs"])
        UC4(["Download TOR documents"])
    end

    EGP[["e-GP"]]

    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
    UC4 --- EGP
```

| Use case | Main flow | Alternative flow |
|---|---|---|
| Search | Enter query/filters → `GET /api/tor` → paginated cards | Query longer than 200 characters or more than 12 terms → 400 |
| Show match in list (extends *Search*) | `includeMatch=true` adds a [F5](F5-Vendor-Profile-and-Matching) result to every row | No profile → `match` is `null` |
| View detail | Open a card → `GET /api/tor/:id` → summary, qualifications, key dates, red flags, conflicts | Not yet read by AI → empty `parsedData`, `extractionStatus = pending` |
| Compare | Select several → `/compare?ids=a,b,c` → one `GET /api/tor/:id` per id, shown side by side | — |
| Download documents (extends *View detail*) | Click button → `GET /api/tor/:id/document` → ZIP URL on e-GP | e-GP has no archive → `available: false` with a link to the project page |

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/tor` | Paginated list; returns only the fields a card needs (`LIST_FIELDS`) |
| GET | `/api/tor/:id` | Full record + `bidWindow` + `displayPhase` + `sources` |
| GET | `/api/tor/:id/document` | e-GP download URL resolved at request time |

All routes require a JWT (`router.use(authenticate)`).

### `GET /api/tor` query parameters

| Param | Values | Notes |
|---|---|---|
| `q` | string | Literal search, `"..."` for phrases, Thai/English synonyms (e.g. เว็บไซต์ = website) |
| `agency` | string | Agency name |
| `budgetMin`, `budgetMax` | number | Reference price range |
| `phase` | `public_hearing` \| `bidding` \| `awarded` \| `cancelled` | |
| `status` | `open` \| `closed` | |
| `openOnly` | `true` | Only projects that still accept bids |
| `needsCheck` | `true` | Only records with source conflicts |
| `techStack` | string | |
| `includeMatch` | `true` | Attach a [F5](F5-Vendor-Profile-and-Matching) match result to each row |
| `scope` | `parsed` (default) \| `new` \| `all` | See rules below |
| `sortBy` | `postingDate` \| `announcedDate` \| `medianPrice` \| `publicHearingEnd` \| `submissionDeadline` | |
| `sortOrder` | `asc` \| `desc` | |
| `page`, `limit` | number | `limit` max 100 |

### Example list response

```json
{
  "data": [
    {
      "_id": "665f...",
      "title": "Information system development ...",
      "agencyName": "Office of ...",
      "phase": "bidding",
      "displayPhase": "bidding",
      "medianPrice": 4850000,
      "submissionDeadline": "2026-11-20T03:00:00.000Z",
      "bidWindow": { "state": "upcoming", "closesAt": "2026-11-20T03:00:00.000Z", "daysUntil": 10, "closedDaysAgo": null },
      "summary": { "overview": "..." },
      "redFlags": [{ "ruleId": "RF-002", "severity": "warning" }],
      "extractionStatus": "completed"
    }
  ],
  "meta": { "total": 57, "page": 1, "limit": 20 }
}
```

### Example `/document` response

```json
{ "data": { "available": true, "projectId": "69049037572", "fileName": "....zip", "downloadUrl": "https://process5.gprocurement.go.th/...", "officialPortalUrl": "https://..." } }
```

## Sequence diagrams

### Search

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as /procurement
    participant R as GET /api/tor
    participant S as TorSearch
    participant M as QualificationMatcher
    participant DC as DataChecks
    participant DB as MongoDB

    U->>FE: Enter query and filters
    FE->>R: GET /api/tor?q=...&openOnly=true&includeMatch=true
    R->>R: Validate q, status, budget, scope
    R->>S: buildTorSearchFilter(q)
    S-->>R: $and of escaped patterns + synonyms
    R->>R: Combine scopeFilter + filters + sort
    par
        R->>DB: TORRecord.find().select(LIST_FIELDS).skip().limit()
    and
        R->>DB: countDocuments()
    and
        R->>DB: VendorProfile.findOne(userId) if includeMatch
    end
    loop Each record
        R->>DC: bidWindow(), displayPhase()
        opt includeMatch and profile exists
            R->>M: matchQualifications(profile, qualifications)
        end
        R->>R: Strip qualifications before sending
    end
    R-->>FE: { data, meta }
    FE-->>U: Result cards
```

### View detail and download documents

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as /procurement/[id]
    participant R as TorRoutes
    participant DB as MongoDB
    participant D as EgpDocumentUrl
    participant E as e-GP

    U->>FE: Open detail page
    par
        FE->>R: GET /api/tor/:id
        R->>DB: TORRecord.findById + TORSource.find
        R-->>FE: record + bidWindow + displayPhase + sources
    and
        FE->>R: GET /api/bookmarks/tor/:id (F6)
    and
        FE->>R: GET /api/tor/:id/match (F5)
    end
    FE-->>U: Summary, qualifications, key dates, red flags

    U->>FE: Click "Download documents"
    FE->>R: GET /api/tor/:id/document
    R->>DB: findById().select(metadata officialPortalUrl)
    alt No projectId
        R-->>FE: 404
    else Has projectId
        R->>D: resolveDownloadUrl(projectId)
        D->>E: infoProcureDocAnnounZip (with Referer header)
        opt No invitation announcement
            D->>E: infoProcureDocAnnounZipTemp
        end
        E-->>D: zipId
        D-->>R: downloadUrl or null
        R-->>FE: available true/false
        FE->>U: Open link to the file on e-GP
    end
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class ProcurementPage {
        <<frontend>>
    }
    class ProcurementDetailPage {
        <<frontend>>
    }
    class ComparePage {
        <<frontend>>
    }
    class TorRoutes {
        <<router>>
        -LIST_FIELDS
        +GET /
        +GET /:id
        +GET /:id/document
        +scopeFilter(scope, now)
        -openOpportunityFilter(now)
    }
    class TorSearch {
        <<service>>
        +MAX_SEARCH_LENGTH = 200
        +MAX_SEARCH_TERMS = 12
        -SEARCH_FIELDS
        -SYNONYMS
        +searchTerms(query) string[]
        +buildTorSearchFilter(query)
    }
    class DataChecks {
        <<service>>
        +STALE_AFTER_DAYS = 60
        +bidWindow(closesAt, now) BidWindow
        +displayPhase(phase, closesAt, now) DisplayPhase
    }
    class EgpDocumentUrl {
        <<service>>
        +EGP_DOWNLOAD_ENDPOINT
        +EGP_REFERER
        +resolveDownloadUrl(projectId)
        +buildDownloadUrl(zipId)
    }
    class QualificationMatcher {
        <<service · F5>>
    }
    class EgpClient {
        <<service>>
        +getLatestZipInfo(projectId)
    }
    class BidWindow {
        <<interface>>
        +state upcoming|today|closed|unknown
        +closesAt Date
        +daysUntil number
        +closedDaysAgo number
    }
    class TORRecord {
        <<model>>
    }
    class TORSource {
        <<model>>
    }

    ProcurementPage ..> TorRoutes
    ProcurementDetailPage ..> TorRoutes
    ComparePage ..> TorRoutes
    TorRoutes ..> TorSearch
    TorRoutes ..> DataChecks
    TorRoutes ..> EgpDocumentUrl
    TorRoutes ..> QualificationMatcher
    TorRoutes ..> TORRecord
    TorRoutes ..> TORSource
    DataChecks ..> BidWindow
    EgpDocumentUrl ..> EgpClient
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    TORRECORDS ||--o{ TORSOURCES : "sources"
    TORRECORDS {
        ObjectId _id PK
        string title
        string agencyName
        string phase
        number budget
        number medianPrice
        date postingDate
        date publicHearingEnd
        date submissionDeadline
        string officialPortalUrl
        object summary
        object parsedData
        array redFlags
        object dataChecks
        string extractionStatus
        array tags
        object metadata "projectId"
    }
    TORSOURCES {
        ObjectId _id PK
        ObjectId torRecordId FK
        string portalName
        string sourceUrl
        date scrapedAt
    }
```

Indexes used here: text index `tor_text_search`, `{ agencyName, postingDate }`, `tags`, `extractionStatus`.

## Rules

| Rule | Why |
|---|---|
| `scope=parsed` (default) shows only TORs the AI has finished reading | The product is built on read TORs |
| `scope=new` adds still-open projects not yet read | A project in public hearing must not disappear while it waits for the AI queue |
| `displayPhase` becomes `closed` once the bid date has passed, even if egp2 still says "in progress" | Never show a closed project as biddable |
| `bidWindow` is computed on every request, never stored | It changes with the clock |
| Search terms are escaped before building a regex | User input is never run as a regex |
| PDFs are not stored; e-GP is asked at click time | Always the latest file, and no copies of documents that may name individuals |

## Findings

| Issue | Impact |
|---|---|
| The `agency` filter passes user text into `$regex` unescaped (unlike `q`) | Special characters can break or slow the query |
| The compare page calls `fetch` directly instead of the shared `api` client | Two places to update if token handling changes |
