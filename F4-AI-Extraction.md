# F4 · AI Extraction

> [← System Overview](Overview) · Main code: `backend/src/services/ai/`, `backend/scripts/extract-tors.ts`, `backend/scripts/eval-prompt.ts`, `backend/eval/gold/`

## Purpose

Read each project's e-GP document set (the TOR, usually a scan; the bidding document; the announcement) and fill the `TORRecord` with structured data: scope of work, bidder qualifications, evaluation criteria, key dates, payment terms, tech requirements, a summary and red flags.

The work is split clearly between the AI and code:

| Who reads it | What | Why |
|---|---|---|
| **Gemini** | Scope, qualifications, criteria, prices, conflicts between documents, risk evidence | Free text that code cannot parse |
| **Code** (`archive-facts.ts`) | Bid date, contract duration, document fee, agency | e-GP forms state these in fixed positions; code is more reliable |
| **Code** (`validate-extraction.ts`) | Checks the numbers the AI read | Scans turn ๘ into ๕ |
| **Code** (`red-flag-analyzer.ts`) | Decides red flags | Most risks the model proposed turned out to be normal BMA practice |

**The API never calls Vertex AI.** One TOR takes 20–95 seconds, so extraction runs only in background scripts.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Dev(["👤 Developer"])
    Op(["⚙️ Pipeline operator"])

    subgraph F4["F4 AI Extraction"]
        UC5(["Evaluate a prompt<br/>against the gold set"])
        UC1(["Extract queued TORs"])
        UC2(["Retry failed TORs"])
        UC3(["Refresh bid dates"])
        UC4(["Recompute data checks"])
    end

    AI[["Vertex AI Gemini"]]
    EGP[["e-GP"]]

    Dev --- UC5
    Op --- UC1
    Op --- UC2
    Op --- UC3
    Op --- UC4
    UC5 --- AI
    UC1 --- AI
    UC1 --- EGP
    UC3 --- EGP
```

*Extract queued TORs* always **includes** *Recompute data checks* at the end of a run.

## Commands

| Command | What it does |
|---|---|
| `npm run extract -- --dry-run` | Show the queue without calling the model |
| `npm run extract -- --limit=10` | Extract the first 10 records in the queue |
| `npm run extract -- --retry-failed` | Include `failed` records under the 3-attempt cap |
| `npm run extract -- --refresh-dates` | Re-read e-GP announcements to update bid dates (no model call) |
| `npm run extract -- --check` | Recompute `dataChecks` only |
| `npx tsx scripts/eval-prompt.ts [--cached]` | Score a prompt against hand-labelled TORs in `eval/gold/` |

Configuration: `VERTEX_AI_API_KEY` (express mode, for development) or `VERTEX_AI_PROJECT_ID` + `VERTEX_AI_LOCATION` + service account (production), `VERTEX_AI_MODEL`, `AI_CONFIDENCE_THRESHOLD` (default 0.6), `AI_CIRCUIT_BREAKER_THRESHOLD` (3), `AI_CIRCUIT_BREAKER_COOLDOWN_MS` (60000).

## Internal pipeline

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    ZIP["e-GP ZIP"] --> PICK["document-picker"]

    PICK --> TOR["TOR<br/>(usually scanned)"]
    PICK --> DOC["doc_<br/>bidding document"]
    PICK --> ANN["annoudoc_<br/>announcement"]

    DOC --> SLICE["sliceBiddingDoc<br/>keep sections 2, 6, 8, 9, 10"]
    TOR --> LLM["Gemini<br/>prompt v4"]
    SLICE --> LLM
    LLM --> VAL["validateExtraction"]
    VAL --> PRICE["resolvePrices"]
    PRICE --> RF["analyzeRedFlags"]
    RF --> UPD["toRecordUpdate"]

    ANN --> FACTS["readArchiveFacts"]
    DOC --> FACTS
    FACTS --> UPD

    UPD --> DB[("TORRecord<br/>completed")]
```

## Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant S as extract-tors.ts
    participant DB as MongoDB
    participant TP as TorParser
    participant E as e-GP
    participant CB as CircuitBreaker
    participant AI as Gemini
    participant V as ValidateExtraction
    participant RF as RedFlagAnalyzer

    Op->>S: npm run extract -- --limit=10
    S->>DB: Queue = pending + processing with expired lock (open phases)
    S->>S: Order: public_hearing → bids still open (soonest first) → bids closed

    loop Each record
        S->>DB: Claim (processing + lockedUntil), skip if another run has it
        S->>TP: extractTor(record)
        TP->>E: fetchProjectArchive(projectId)
        E-->>TP: ZIP
        TP->>TP: pickDocument, extractPdfText, sliceBiddingDoc, readArchiveFacts
        alt No TOR in the document set
            TP-->>S: skipped + reason
            S->>DB: extractionStatus = skipped
        else TOR found
            TP->>CB: isOpen()
            alt OPEN
                TP-->>S: circuit_open
                S->>S: Stop the whole run
            else CLOSED or HALF_OPEN
                TP->>AI: generateContent(prompt v4, documents)
                alt Success
                    AI-->>TP: JSON
                    TP->>CB: onSuccess()
                    TP->>V: validateExtraction(extraction, budget)
                    V-->>TP: Corrected values + issues (corrected, filled, review)
                    TP->>RF: analyzeRedFlags(parsed, phase, budget)
                    TP-->>S: TorRecordUpdate
                    S->>DB: parsedData, summary, redFlags, extraction meta → completed
                else Failure
                    TP->>CB: onFailure()
                    TP-->>S: errorCode, retryable
                    alt rate_limited or circuit_open
                        S->>S: Stop the whole run
                    else Other errors
                        S->>DB: attempts += 1 → pending, or failed after 3
                    end
                end
                S->>DB: ExtractionLog.create(prompt, model, tokens, durationMs, success)
            end
        end
    end
    S->>DB: computeDataChecks() for every record (see F7)
```

## Class diagrams

### Document preparation

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class ExtractTorsScript {
        <<script>>
        -MAX_ATTEMPTS = 3
        -claim(record) boolean
        -queue() QueueRecord[]
    }
    class TorParser {
        <<service>>
        +prepareDocuments(zip, opts) PreparedDocuments
        +callModel(prompt, docs) ModelCall
        +toRecordUpdate(extraction, ctx) TorRecordUpdate
        +extractTor(record) Outcome
        +errorCode(e) string
    }
    class ZipReader {
        <<service>>
        +listEntries(zip)
        +readEntry(zip, entry)
    }
    class DocumentPicker {
        <<service>>
        +pickDocument(entries)
    }
    class PdfText {
        <<service>>
        +extractPdfText(pdf)
    }
    class BiddingDoc {
        <<service>>
        +sliceBiddingDoc(text, maxChars)
    }
    class ArchiveFacts {
        <<service>>
        +readArchiveFacts(docs)
    }
    class ThaiNumber {
        <<service>>
        +parseThaiAmountWords(input) number
        +parseThaiDigits(input) number
    }

    ExtractTorsScript ..> TorParser
    TorParser ..> ZipReader
    TorParser ..> DocumentPicker
    TorParser ..> PdfText
    TorParser ..> BiddingDoc
    TorParser ..> ArchiveFacts
    ArchiveFacts ..> ThaiNumber
```

### Model call and post-processing

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class TorParser {
        <<service>>
    }
    class VertexClient {
        <<service>>
        +getAuthMode() express|project
        +assertVertexConfigured()
        +getVertexClient() GoogleGenAI
        +getModelId() string
    }
    class Prompts {
        <<service>>
        +v1
        +v2
        +v3
        +v4
        +activePrompt
    }
    class CircuitBreaker {
        <<class>>
        -state CLOSED|OPEN|HALF_OPEN
        -failureCount number
        -lastFailureTime number
        +isOpen() boolean
        +onSuccess()
        +onFailure()
        +getState()
    }
    class ValidateExtraction {
        <<service>>
        +validateExtraction(extraction, ctx)
        +requiredRegisteredCapital(budget) number
    }
    class ResolvePrices {
        <<service>>
        +resolvePrices(sources) ResolvedPrices
        +isPlausibleMedianPrice(median, budget)
        +hasDroppedDigits(short, full)
    }
    class RedFlagAnalyzer {
        <<service>>
        +analyzeRedFlags(parsed, ctx) IRedFlag[]
        +dailyPenaltyPercent(text) number
    }
    class CircuitOpenError {
        <<class>>
    }
    class VertexConfigError {
        <<class>>
    }

    TorParser ..> Prompts
    TorParser ..> VertexClient
    TorParser --> "1" CircuitBreaker : aiCircuitBreaker
    TorParser ..> ValidateExtraction
    TorParser ..> ResolvePrices
    TorParser ..> RedFlagAnalyzer
    VertexClient ..> VertexConfigError : throws
    CircuitBreaker ..> CircuitOpenError : open → TorParser throws
```

`CircuitOpenError` and `VertexConfigError` both extend `Error`.

## State diagrams

### `extractionStatus`

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction TB
    [*] --> pending : created by F3
    pending --> processing : claim lock
    processing --> completed : success
    processing --> skipped : no TOR
    processing --> failed : gave up
    processing --> pending : retry
    failed --> pending : --retry-failed
    completed --> pending : TOR changed
```

| Transition | When |
|---|---|
| *retry* | Retryable failure with `attempts` below 3, or the lock expired after a crashed run |
| *gave up* | 3 attempts reached, or a non-retryable error |
| *TOR changed* | `--refresh-dates` sees a different TOR file on e-GP |

### `CircuitBreaker`

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> CLOSED
    CLOSED --> OPEN : 3 failures
    OPEN --> HALF_OPEN : after 60 s cooldown
    HALF_OPEN --> CLOSED : probe succeeds
    HALF_OPEN --> OPEN : probe fails
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    TORRECORDS ||--|| PARSED_DATA : "parsedData"
    TORRECORDS ||--|| EXTRACTION_META : "extraction"
    TORRECORDS ||--o| SUMMARY : "summary"
    TORRECORDS ||--o{ RED_FLAG : "redFlags"
    TORRECORDS ||--o{ EXTRACTIONLOGS : "logs"
    PARSED_DATA ||--o{ QUALIFICATION : "qualifications"
    PARSED_DATA ||--o| KEY_DATES : "keyDates"
    PARSED_DATA ||--o{ TECH_REQUIREMENT : "techRequirements"
    PARSED_DATA ||--o{ PAYMENT_TERM : "paymentTerms"
    PARSED_DATA ||--o{ RISK_CLAUSE : "riskClauses"
    PARSED_DATA ||--o{ DOCUMENT_CONFLICT : "documentConflicts"

    TORRECORDS {
        ObjectId _id PK
        string extractionStatus
        string extractionError
        array sourceDocuments
    }
    PARSED_DATA {
        string workType "development | license | hardware | maintenance | service | other"
        object scopeOfWork "content, confidence"
        object medianPrice "value, confidence, source"
        object documentPrices
        object evaluationCriteria "method, weights"
    }
    QUALIFICATION {
        string criterion
        string type "contract_value | company_age | registered_capital | net_worth | personnel | tech_stack | certification | other"
        mixed minimumValue
        string unit "THB | years | persons | text"
        boolean isMandatory
        boolean isBoilerplate
        string alternativeGroup
        string source "bidding_doc | tor | both"
        number sourcePage
        number confidence
    }
    KEY_DATES {
        string documentStage "final | draft"
        object submissionDate "date, closesAt, status"
        object contractDurationDays
        object warrantyMonths
        object documentFeePeriod
    }
    TECH_REQUIREMENT {
        string name
        string category
        boolean isMandatory
    }
    PAYMENT_TERM {
        number installment
        number percent
        string condition
    }
    RISK_CLAUSE {
        string clauseText
        string category
        string reason
        number sourcePage
    }
    DOCUMENT_CONFLICT {
        string topic
        string torText
        string biddingDocText
    }
    SUMMARY {
        string overview
        array keyPoints
        array deliverables
        number confidence
    }
    RED_FLAG {
        string ruleId
        string severity "info | warning | critical"
        string clauseText
        string reason
        string recommendedAction
    }
    EXTRACTION_META {
        string promptVersion
        string modelVersion
        date extractedAt
        number attempts
        date lockedUntil
        boolean needsReview
        number inputTokens
        number outputTokens
        array issues
    }
    EXTRACTIONLOGS {
        ObjectId _id PK
        ObjectId torRecordId FK
        string promptVersion
        string modelVersion
        boolean success
        string errorCode
        number durationMs
        object usage
        string pdfSha256
        string rawResponse
        date createdAt "TTL 90 days"
    }
```

## Red flag rules

| Rule | Name | Condition | Severity |
|---|---|---|---|
| RF-001 | Brand or spec lock | Model found a brand_lock/narrow_spec clause with no "or equivalent", not a dealer letter, and not a renewal/maintenance of an existing system | critical |
| RF-002 | Past-work bar too high | Required past contract value > 50 % of the budget | warning (≥ 100 % = critical) |
| RF-004 | Penalty above the rule | Daily penalty rate > 0.20 % | warning |

Conflicts between the TOR and the bidding document are reported in `documentConflicts`, not as red flags.

## Number validation rules

| Check | Action |
|---|---|
| Digits disagree with the amount written in words | Trust the words (logged as `corrected`) |
| Registered capital does not match the Comptroller General's Department tier | Keep the value read, set `needsReview` |
| "1 in 4 of the budget" | Compute from the real budget (logged as `filled`) |
| Net worth "must be positive" | Set 0 |

## Findings

| Issue | Impact |
|---|---|
| `rules/red-flag-rules.json` lists RF-001 to RF-005 with meanings that don't match the code (RF-004 in JSON is "rare certification"), and the code only implements 001, 002 and 004 | Anyone reading the JSON will misunderstand the flags |
| `ExtractionLog.jobId` exists in the schema but `extract-tors` never creates an `IngestJob` | Runs cannot be reviewed as a batch, only per record |
