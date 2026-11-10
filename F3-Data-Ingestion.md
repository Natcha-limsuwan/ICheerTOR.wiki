# F3 · Data Ingestion

> [← System Overview](Overview) · Main code: `backend/src/services/ingestion/`, `backend/scripts/poll-egp-rss.ts`, `backend/scripts/ingest-egp2.ts`

## Purpose

Find new software procurement projects on government sites and create a `TORRecord` with status `pending`, ready for [F4 AI Extraction](F4-AI-Extraction). This feature has **no REST API and never calls the AI**; it runs as scripts in the `tools` container.

| Source | Coverage | What it provides | Script |
|---|---|---|---|
| e-GP RSS feed (Comptroller General's Department) | Nationwide | Project number + title (latest 20 items only, no history) | `poll-egp-rss.ts` |
| BMA egp2 | Bangkok only | Contract status, announcement type, hearing dates, prices | `ingest-egp2.ts` |

Both sources build the same `deduplicationHash` from the **e-GP project number**, so a project found by both ends up as one record.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Op(["⚙️ Pipeline operator"])

    subgraph F3["F3 Data Ingestion"]
        UC1(["Poll RSS for new projects"])
        UC2(["Create records from candidates"])
        UC3(["Ingest BMA projects from egp2"])
        UC4(["View RSS report"])
    end

    RSS[["e-GP RSS"]]
    DOC[["e-GP documents"]]
    EGP2[["egp2"]]

    Op --- UC1
    Op --- UC2
    Op --- UC3
    Op --- UC4
    UC1 --- RSS
    UC2 --- DOC
    UC3 --- EGP2
```

Both *Poll RSS* and *Ingest from egp2* **include** the software filter; *Ingest from egp2* also **includes** phase resolution. *Create records* **extends** *Poll RSS* when run with `--ingest`.

## Commands (instead of an API)

| Command | What it does |
|---|---|
| `npm run rss -- --dry-run` | Fetch and print, write nothing |
| `npm run rss` | One poll, store candidates |
| `npm run rss -- --ingest` | Poll + create TORRecords |
| `npm run rss -- --ingest-only` | Create records from stored candidates |
| `npm run rss -- --watch --ingest` | Every 15 minutes, Mon–Fri 08:30–17:00 |
| `npm run rss -- --report` | Summary of what was seen and kept |
| `npx tsx scripts/ingest-egp2.ts [--dry-run] [--year=2570] [--include-awarded]` | Ingest from egp2 |

Run with `docker compose --profile tools run --rm tools <command>`.

### External endpoints

| System | Endpoint | Notes |
|---|---|---|
| e-GP RSS | `process.gprocurement.go.th/EPROCRssFeedWeb/egpannouncerss.xml?anounceType=B0\|D0` | RSS 2.0 in Windows-874, not behind Cloudflare |
| egp2 | `egp2.bangkok.go.th/appapi/api` | Plain JSON, no key; routes taken from the Zodios contract in the site bundle |
| e-GP approval/upload | `process5.gprocurement.go.th/egp-approval-service/...`, `.../egp-upload-service/v1/downloadFileTest` | Must send a `Referer` header, otherwise the WAF answers 200 with a "Request Rejected" page |

## Sequence diagrams

### Poll RSS and create records

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant S as poll-egp-rss.ts
    participant P as RssPoll
    participant C as EgpRssClient
    participant F as classifyTitle
    participant I as RssIngest
    participant E as e-GP
    participant DB as MongoDB

    Op->>S: npm run rss -- --watch --ingest
    loop Every 15 min in office hours
        loop announceType = B0 (draft TOR), D0 (invitation)
            S->>P: pollOnce(type)
            P->>DB: RssPollState.lastWindow
            P->>C: fetchRssFeed(type)
            C->>E: GET egpannouncerss.xml
            E-->>C: Latest 20 items
            P->>P: diffWindow(lastWindow, items)
            opt New window does not overlap the old one
                P->>DB: stats.gaps += 1 (items may have been missed)
            end
            loop Each unseen item
                P->>F: classifyTitle(title)
                alt Clearly software work
                    P->>DB: RssCandidate.create(status = new)
                end
            end
            P->>DB: Update RssPollState
        end
        loop Candidates with status = new
            S->>I: ingestCandidate(c)
            I->>E: Fetch document set (announcement + bidding document)
            I->>I: Read agency, reference price, bid date in code
            I->>I: budget = bid bond ÷ 5 %
            alt Record already exists from egp2 (same hash)
                I->>DB: Leave it unchanged, only link torRecordId
            else New
                I->>DB: TORRecord.create(extractionStatus = pending)
            end
            I->>DB: Candidate → ingested, or stays new to retry (max 5)
        end
    end
```

### Ingest from egp2

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant S as ingest-egp2.ts
    participant API as Egp2Client
    participant SF as SoftwareFilter
    participant PM as PhaseMapper
    participant DB as MongoDB

    Op->>S: npx tsx scripts/ingest-egp2.ts
    S->>DB: IngestJob.create(type = ingest, status = running)
    S->>API: fetchAllProjects(fiscal year, open announcement types)
    API-->>S: Project rows
    loop Each project
        S->>SF: scoreSoftware(projectName)
        alt Score below 4
            S->>S: Skip
        else Software work
            S->>API: fetchDetail(projectId), fetchTors(projectId)
            S->>PM: resolvePhase(contractStatus, announceType)
            PM-->>S: phase, isOpen, reason
            S->>S: Build tags (software, y2570, phase, open, e-bidding)
            S->>S: updateOne upsert by torDedupeHash(projectNumber)
        end
    end
    S->>DB: TORRecord.bulkWrite(ops)
    S->>DB: IngestJob.status = completed + counts
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class PollEgpRssScript {
        <<script>>
    }
    class IngestEgp2Script {
        <<script>>
    }
    class RssPoll {
        <<service>>
        +RSS_WINDOW = 20
        +diffWindow(previous, items) WindowDiff
        +classifyTitle(title) verdict, score, reason
        +pollOnce(type)
    }
    class RssIngest {
        <<service>>
        +MAX_INGEST_ATTEMPTS = 5
        +thaiFiscalYear(isoDate) number
        +ingestCandidate(c) IngestResult
        +promoteToBidding(projectNumbers)
    }
    class Egp2Client {
        <<service>>
        +ANNOUNCE_TYPE
        +OPEN_ANNOUNCE_TYPES
        +fetchProjects(filter)
        +fetchAllProjects(filter)
        +fetchPlans(filter)
        +fetchAnnouncements(projectId)
        +fetchDetail(projectId)
        +fetchTors(projectId)
    }
    class PhaseMapper {
        <<service>>
        -CANCELLED
        -CLOSED
        -IN_PROGRESS
        +resolvePhase(contractStatus, announceType) PhaseResult
    }
    class EgpRssClient {
        <<service>>
        +RSS_URL
        +RSS_TYPES
        +fetchRssFeed(type, deptId) RssFeed
        +parseRss(xml, type) RssFeed
    }
    class SoftwareFilter {
        <<service>>
        +SOFTWARE_THRESHOLD = 4
        +UNCERTAIN_THRESHOLD = 2
        +scoreSoftware(...texts) FilterResult
    }
    class Dedupe {
        <<service>>
        +torDedupeHash(projectNumber) string
    }
    class EgpClient {
        <<service>>
        +getZipInfo(projectId)
        +getLatestZipInfo(projectId)
        +downloadZip(zipId) Buffer
        +fetchProjectArchive(projectId)
    }
    class ArchiveFacts {
        <<service>>
        +readArchiveFacts(docs)
        +readAgencyName(docs)
        +readSubmissionDate(docs)
    }
    class EgpMaintenance {
        <<service>>
        +assertNotMaintenance(body)
    }

    PollEgpRssScript ..> RssPoll
    PollEgpRssScript ..> RssIngest
    IngestEgp2Script ..> Egp2Client
    IngestEgp2Script ..> PhaseMapper
    IngestEgp2Script ..> SoftwareFilter
    IngestEgp2Script ..> Dedupe
    RssPoll ..> EgpRssClient
    RssPoll ..> SoftwareFilter
    RssIngest ..> Dedupe
    RssIngest ..> EgpClient
    RssIngest ..> ArchiveFacts
    EgpClient ..> EgpMaintenance
```

## State diagrams

### Project phase (`resolvePhase`)

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction TB
    [*] --> public_hearing : draft TOR
    public_hearing --> bidding : invitation published
    bidding --> awarded : contract signed
    public_hearing --> cancelled : cancelled
    bidding --> cancelled : cancelled
    awarded --> [*]
    cancelled --> [*]
```

A project first seen with an invitation starts directly in `bidding`. A project whose egp2 status is already "contract signed / delivered / inspected / paid" starts directly in `awarded`. An **unknown** status is also treated as `awarded` (closed) on purpose.

### RSS candidate

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction TB
    [*] --> new : title passes filter
    new --> ingested : record created / exists
    new --> skipped : no documents x5
    new --> failed : error x5
```

A candidate stays `new` and is retried on the next run while e-GP has no document set yet or an error occurs, until `attempts` reaches 5.

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    RSSPOLLSTATES ||--o{ RSSCANDIDATES : "announceType"
    RSSCANDIDATES |o--o| TORRECORDS : "torRecordId"

    RSSPOLLSTATES {
        ObjectId _id PK
        string announceType UK "B0 | D0"
        array lastWindow
        date lastPolledAt
        date lastSuccessAt
        string lastError
        string lastMaintenanceNotice
        object stats "polls, failures, seen, kept, gaps"
    }
    RSSCANDIDATES {
        ObjectId _id PK
        string projectNumber UK
        string announceType
        string title
        number filterScore
        string filterReason
        string status "new | ingested | skipped | failed"
        number attempts
        ObjectId torRecordId FK
    }
    TORRECORDS {
        ObjectId _id PK
        string deduplicationHash UK
        string title
        string agencyName
        string phase
        number budget
        number medianPrice
        date publicHearingEnd
        date submissionDeadline
        array tags "software, open, e-bidding, uncertain-classification"
        object metadata "projectId, source, filterScore, contractStatus, phaseReason"
        string extractionStatus "pending"
    }
    INGESTJOBS {
        ObjectId _id PK
        string type "ingest"
        string trigger "cron | manual | admin"
        string status "running | completed | failed"
        object counts "fetched, created, updated"
        array failures
    }
```

`INGESTJOBS` has no foreign key; it only records counts for each egp2 run so [F8](F8-Admin-and-Monitoring) can report pipeline health.

## Rules

| Rule | Why |
|---|---|
| Keywords are tiered: strong (+4) and weak (+1); a record needs ≥ 4 | Broad words alone once matched a drainage tunnel ("ระบบ") and eye drops ("คอมพิวเตอร์") |
| Scores of 2–3 are tagged `uncertain-classification` | So the keyword list can be tuned later |
| Phase is decided by **contract status** first, announcement type second | Reading only the announcement type once showed 53 of 101 closed projects as open |
| Unknown status = closed | Wrongly hiding costs one opportunity; wrongly showing as open wastes users' time and trust |
| RSS must be polled often and warns when windows don't overlap | The feed only shows the latest 20 items, with no paging |
| egp2 ingest does not download PDFs; it stores only `projectId` | Following the advisor's guidance not to keep PDFs locally |
| egp2 ingest does not read bidder names or tax IDs | PDPA |

## Findings

| Issue | Impact |
|---|---|
| No real scheduler; `POST /api/cron/scrape` is a stub | Scripts must be run by hand or left running with `--watch` (the RSS poller once stopped for 9 days in October 2026 without anyone noticing) |
| The `TORSource` model exists but nothing writes to it | `sources` in `GET /api/tor/:id` is always empty |
| `ingestion/README.md` still says Vertex AI is not set up | Docs are older than the code |
