# F4 · AI Extraction

> [← System Overview](Overview) · Status: design draft

## Goal

Read each project's document set and fill the TOR with structured data: scope, bidder qualifications, evaluation criteria, key dates, payment terms, tech requirements, a short summary and red flags.

| Document | How it will be read |
|---|---|
| TOR (usually a scan) | Send the PDF to Gemini |
| Bidding document (e-GP form, has text) | Extract text → send key sections to Gemini + read fields with code |
| Announcement (e-GP form, has text) | Extract text → read dates and prices with code only |

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Job(["⚙️ Scheduler"])

    subgraph F4["F4 AI Extraction"]
        UC1(["Extract queued TORs"])
        UC2(["Retry failed TORs"])
    end

    AI[["Vertex AI Gemini"]]
    EGP[["e-GP documents"]]

    Job --- UC1
    Job --- UC2
    UC1 --- EGP
    UC1 --- AI
```

*Extract* always includes a validation step done by code (see Flow).

## Flow

```text
job extract_tors(limit):
    queue = TORs where status = "pending"
            order by: public hearing first, then nearest deadline
    for tor in queue[:limit]:
        if not lock(tor): continue            # avoid two jobs paying for one TOR
        tor.status = "processing"

        zip  = download documents from e-GP
        docs = pick TOR, bidding doc, announcement from zip
        if no TOR in docs:
            tor.status = "skipped"; continue

        facts  = read_fixed_fields(announcement, bidding_doc)   # regex: dates, price
        result = gemini(TOR pdf + bidding doc sections, schema)  # one call
        result = validate(result, facts, tor.budget)
        result.redFlags = apply_rules(result)

        save result; tor.status = "completed"

    on error:
        tor.attempts += 1
        tor.status = attempts < 3 ? "pending" : "failed"
```

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Q[("TOR · pending")] --> L["Lock"]
    L --> D["Download docs"]
    D --> R["Code reads<br/>form fields"]
    D --> G["Gemini reads<br/>TOR"]
    R --> V["Validate"]
    G --> V
    V --> F["Red-flag rules"]
    F --> S[("TOR · completed")]
```

### Validation (code, no second AI call)

```text
validate(result, facts, budget):
    if facts.deadline exists:  result.deadline = facts.deadline   # code wins
    if digits != amount in words: trust the words
    if price differs from egp2:   keep egp2, mark needsReview
    if result.field.confidence < 0.6: mark needsReview
```

### Red-flag rules (draft)

| Rule | Condition |
|---|---|
| Brand lock | Spec names a brand without "or equivalent" |
| High experience bar | Required past-contract value > 50% of budget |
| High penalty | Daily penalty > 0.20% |

## State

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> pending
    pending --> processing : lock
    processing --> completed : success
    processing --> skipped : no TOR
    processing --> pending : retry
    processing --> failed : 3 attempts
    failed --> pending : manual retry
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    TOR ||--|| PARSED_DATA : has
    PARSED_DATA ||--o{ QUALIFICATION : lists
    TOR ||--o{ RED_FLAG : has
    TOR {
        string status
        number attempts
        boolean needsReview
    }
    PARSED_DATA {
        string scope
        string workType
        object keyDates
        object criteria
    }
    QUALIFICATION {
        string text
        string type
        number minValue
        boolean mandatory
        number confidence
    }
    RED_FLAG {
        string ruleId
        string severity
        string reason
    }
```

## Design decisions

- **AI runs in the background only**, never inside an API request.
- **One model call per TOR**; all checking after that is code.
- **Code beats AI** for fields printed on fixed e-GP forms.
- **Red flags come from rules**, not the model's opinion.
- **Circuit breaker**: stop the run after repeated AI errors to save quota.

## Open questions

- Which Gemini model gives the best cost/accuracy for Thai scans?
- How to measure accuracy? (proposal: a small hand-labelled "gold set")
