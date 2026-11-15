# F3 · Data Ingestion

> [← System Overview](Overview) · Status: design draft

## Goal

Find new software procurement projects from government sources and create a TOR record with status `pending`, ready for F4.

| Source | What it gives |
|---|---|
| e-GP RSS feed | Newest announcements nationwide (only the latest ~20 items) |
| BMA egp2 API | Bangkok projects with contract status and dates |

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Job(["⚙️ Scheduler"])

    subgraph F3["F3 Data Ingestion"]
        UC1(["Poll RSS feed"])
        UC2(["Sync egp2 projects"])
    end

    RSS[["e-GP RSS"]]
    EGP2[["egp2 API"]]

    Job --- UC1
    Job --- UC2
    UC1 --- RSS
    UC2 --- EGP2
```

Both use cases include two internal steps: *filter software work* and *decide project phase* (see Flow).

## Interface

No public API. Runs as background jobs:

| Job | Schedule (proposal) |
|---|---|
| `poll-rss` | Every 15 min, office hours |
| `sync-egp2` | A few times per day |

## Flow

```text
job poll_rss():
    items = fetch RSS feed
    for item in items not seen before:
        if is_software(item.title):
            save candidate(item.projectNumber)

job sync_egp2():
    projects = fetch egp2 projects for this fiscal year
    for p in projects:
        if not is_software(p.name): continue
        phase = decide_phase(p.contractStatus, p.announceType)
        upsert TOR by projectNumber:
            title, agency, price, dates, phase
            status = "pending" (only when new)

function is_software(text):
    score = sum of keyword weights   # e.g. "ระบบสารสนเทศ" strong, "ระบบ" weak
    return score >= threshold

function decide_phase(contractStatus, announceType):
    if contract signed → "awarded"
    if cancelled       → "cancelled"
    if invitation      → "bidding"
    if draft TOR       → "public_hearing"
    otherwise          → treat as closed   # safe default
```

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    A["Fetch from source"] --> B{"Software?"}
    B -->|no| X["Skip"]
    B -->|yes| C["Decide phase"]
    C --> D["Upsert TOR<br/>by project number"]
    D --> E[("TOR · pending")]
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    TOR {
        id id PK
        string projectNumber UK "from e-GP"
        string title
        string agency
        number budget
        number medianPrice
        date deadline
        string phase
        string status "pending"
    }
    RSS_CANDIDATE {
        string projectNumber UK
        string title
        string state "new | ingested | failed"
    }
    RSS_CANDIDATE |o--o| TOR : becomes
```

## Design decisions

- **One record per project.** Both sources use the e-GP project number as the unique key, so duplicates merge.
- **Unknown status = closed.** Hiding a project by mistake is better than showing a closed one as open.
- **Keyword filter has strong and weak words** so generic words like "ระบบ" alone don't let in non-software projects.

## Open questions

- How often must RSS be polled so we don't miss items (feed only shows ~20)?
- Use a real scheduler (cron) or a long-running script?
