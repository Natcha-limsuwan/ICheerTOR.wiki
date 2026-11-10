# F5 · Vendor Profile & Qualification Matching

> [← System Overview](Overview) · Main code: `backend/src/routes/profile.routes.ts`, `backend/src/services/matching/qualification-matcher.ts`, `backend/src/db/models/vendor-profile.ts`, `frontend/app/(dashboard)/profile/`

## Purpose

Users enter their company data (past contracts, capital, staff, tech stack, certifications). The system compares it with the bidder qualifications that [F4](F4-AI-Extraction) extracted from a TOR and answers two questions:

1. **Can we bid?** → `eligibilityStatus`, based on mandatory requirements only.
2. **How good a fit is it?** → `fitScore` from 0 to 1 across five dimensions.

Match results are **computed on every request and never stored**, because both the profile and the TOR can change at any time.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])

    subgraph F5["F5 Vendor Profile & Matching"]
        UC1(["Create company profile"])
        UC2(["Edit company profile"])
        UC3(["Check eligibility for a TOR"])
        UC4(["See fit score in the TOR list"])
    end

    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
```

*Check eligibility* **extends** F2 *View TOR detail* and **includes** *Create company profile* (a profile must exist). *See fit score* **extends** F2 *Search* via `includeMatch=true`.

| Use case | Main flow | Alternative flow |
|---|---|---|
| Create profile | Fill the form at `/profile` → `POST /api/profile` → `maxContractValue` computed | Already exists → 409; invalid data → 400 |
| Check eligibility | Open TOR detail → `GET /api/tor/:id/match` → per-criterion result with reasons in Thai | No profile → 400, user is sent to the form; TOR not yet read → `unknown` |

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/profile` | Current user's profile |
| POST | `/api/profile` | Create (201) / already exists (409) |
| PUT | `/api/profile` | Update (ignores `userId`, `_id`, `maxContractValue` in the body) |
| GET | `/api/tor/:id/match` | Match result for one TOR |
| GET | `/api/tor?includeMatch=true` | Adds `match` to every row of the list (see [F2](F2-TOR-Search-and-Detail)) |

### Example profile body

```json
{
  "companyName": "Example Co., Ltd.",
  "companyAge": 6,
  "foundedYear": 2563,
  "registeredCapital": 5000000,
  "techStacks": ["React", "Node.js", "PostgreSQL"],
  "interestedCategories": ["development"],
  "teamSize": 15,
  "pastContracts": [
    { "description": "Online registration system", "value": 3500000, "year": 2568, "agencyName": "Example Department", "agencyType": "government" }
  ],
  "credentials": [{ "name": "ISO/IEC 29110", "issuedBy": "TISI" }],
  "personnel": [{ "role": "Project Manager", "count": 1, "certifications": ["PMP"] }]
}
```

### Example `/match` response

```json
{
  "data": {
    "torRecordId": "665f...",
    "eligibilityStatus": "incomplete",
    "overallStatus": "incomplete",
    "fitScore": 0.72,
    "matchScore": 0.72,
    "dataCoverage": 0.8,
    "counts": { "pass": 4, "fail": 0, "unknown": 1 },
    "standardClausesSkipped": 6,
    "breakdown": {
      "experience": { "label": "ผลงานใกล้เคียง", "weight": 30, "score": 0.9, "coverage": 1, "applicable": true, "reasons": ["..."] },
      "technology": { "label": "เทคโนโลยีและมาตรฐาน", "weight": 25, "score": null, "coverage": 0, "applicable": true, "reasons": [] }
    },
    "criteria": [
      {
        "criterion": "Past contract of the same type worth at least 2,000,000 THB",
        "type": "contract_value",
        "status": "pass",
        "isMandatory": true,
        "profileValue": 3500000,
        "requiredValue": 2000000,
        "gap": null,
        "bridgeable": null,
        "lowConfidence": false,
        "alternativeGroup": null,
        "reason": "..."
      }
    ]
  }
}
```

Labels and reasons are returned in Thai for display.

## Sequence diagrams

### Check eligibility

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as /procurement/[id]
    participant R as GET /api/tor/:id/match
    participant DB as MongoDB
    participant M as QualificationMatcher

    U->>FE: Open TOR detail
    FE->>R: GET /api/tor/:id/match
    R->>DB: VendorProfile.findOne({ userId })
    alt No profile
        R-->>FE: 400 "Create a profile first"
        FE-->>U: Button to /profile
    else Profile exists
        R->>DB: TORRecord.findById(id)
        alt Not found
            R-->>FE: 404
        else Found
            R->>M: matchQualifications(profile, qualifications, context)
            M->>M: Drop isBoilerplate clauses (counted in standardClausesSkipped)
            loop Each remaining criterion
                alt Checkable type
                    M->>M: evaluateContractValue / CompanyAge / RegisteredCapital / Personnel / TechStack / Certification
                else Other type (net_worth, other)
                    M->>M: unknown, "cannot be checked automatically"
                end
                M->>M: lowConfidence = confidence < AI_CONFIDENCE_THRESHOLD
            end
            M->>M: requirementStatuses() merges each alternativeGroup into one requirement
            M->>M: eligibilityStatus from mandatory requirements
            M->>M: buildFitBreakdown() over 5 dimensions → fitScore, dataCoverage
            M-->>R: MatchResult
            R-->>FE: 200
            FE-->>U: Overall status + per-criterion results + reasons
        end
    end
```

### Create profile

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as /profile
    participant R as POST /api/profile
    participant VP as VendorProfile model
    participant DB as vendorprofiles

    U->>FE: Fill in company data and save
    FE->>R: POST /api/profile
    R->>DB: findOne({ userId })
    alt Already exists
        R-->>FE: 409 CONFLICT
    else Not yet
        R->>VP: create({ ...body, userId })
        VP->>VP: pre-save: maxContractValue = max(pastContracts.value)
        VP->>DB: insert
        R-->>FE: 201 { data: profile }
    end
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class ProfileRoutes {
        <<router>>
        +GET /
        +POST /
        +PUT /
    }
    class TorRoutes {
        <<router>>
        +GET /:id/match
    }
    class QualificationMatcher {
        <<service>>
        +matchQualifications(profile, qualifications, context) MatchResult
        -evaluateContractValue()
        -evaluateCompanyAge()
        -evaluateRegisteredCapital()
        -evaluatePersonnel()
        -evaluateTechStack()
        -evaluateCertification()
        -requirementStatuses(criteria)
        -buildFitBreakdown()
        -textSimilarity(a, b)
    }
    class VendorProfile {
        <<model>>
        +companyName
        +companyAge
        +registeredCapital
        +pastContracts
        +maxContractValue
        +techStacks
        +credentials
        +personnel
        +preSave()
    }
    class IQualification {
        <<interface · F4>>
    }
    class MatchContext {
        <<interface>>
        +title
        +scopeOfWork
        +workType
        +budget
        +contractDurationDays
        +techRequirements
    }
    class MatchResult {
        <<interface>>
        +eligibilityStatus eligible|ineligible|incomplete|unknown
        +fitScore number
        +dataCoverage number
        +breakdown
        +counts pass, fail, unknown
        +criteria CriterionMatch[]
        +standardClausesSkipped number
    }
    class CriterionMatch {
        <<interface>>
        +criterion string
        +type string
        +status pass|fail|unknown
        +isMandatory boolean
        +profileValue
        +requiredValue
        +gap
        +bridgeable boolean
        +lowConfidence boolean
        +alternativeGroup string
        +reason string
    }
    class MatchBreakdownItem {
        <<interface>>
        +label string
        +weight number
        +score number
        +coverage number
        +applicable boolean
        +reasons string[]
    }

    ProfileRoutes ..> VendorProfile
    TorRoutes ..> QualificationMatcher
    QualificationMatcher ..> VendorProfile
    QualificationMatcher ..> IQualification
    QualificationMatcher ..> MatchContext
    QualificationMatcher ..> MatchResult
    MatchResult *-- CriterionMatch
    MatchResult *-- MatchBreakdownItem
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USERS ||--o| VENDORPROFILES : "userId"
    VENDORPROFILES ||--o{ PAST_CONTRACT : "pastContracts"
    VENDORPROFILES ||--o{ CREDENTIAL : "credentials"
    VENDORPROFILES ||--o{ PERSONNEL : "personnel"

    USERS {
        ObjectId _id PK
    }
    VENDORPROFILES {
        ObjectId _id PK
        ObjectId userId FK, UK
        string companyName
        number companyAge
        number foundedYear
        number registeredCapital
        number maxContractValue "computed"
        array techStacks
        array interestedCategories
        number teamSize
    }
    PAST_CONTRACT {
        string description
        number value
        number year
        string agencyName
        string agencyType "government | private | unknown"
    }
    CREDENTIAL {
        string name
        string issuedBy
        date expiresAt
    }
    PERSONNEL {
        string role
        number count
        array certifications
    }
```

## Matching rules

### Eligibility status

| Status | Condition |
|---|---|
| `eligible` | Every mandatory requirement passes |
| `ineligible` | At least one mandatory requirement fails |
| `incomplete` | Nothing fails, but some mandatory requirements cannot be checked |
| `unknown` | The TOR has no checkable qualifications yet |

- **"Unknown" never counts as "pass".** Telling a team it qualifies when we simply don't know is the failure the matcher must avoid.
- **Alternative groups** (e.g. net worth OR registered capital OR credit line) count as one requirement: it passes if any member passes and fails only if all fail.
- Standard clauses every TOR has (not bankrupt, registered on e-GP, etc.) are self-declared by the bidder and are not checked.
- A qualification without an explicit mandatory flag is treated as **mandatory**.

### Fit score

| Dimension | Weight |
|---|---|
| Similar past work (experience) | 30 |
| Technology and standards (technology) | 25 |
| Staff and certifications (personnel) | 20 |
| Capacity for the project size (capacity) | 15 |
| Preferred work types (preference) | 10 |

Dimensions the TOR does not ask about are dropped. A dimension with no evidence scores a neutral 0.5, so one known pass can never show as a 100 % match, and `dataCoverage` tells how much of the score rests on real evidence.
