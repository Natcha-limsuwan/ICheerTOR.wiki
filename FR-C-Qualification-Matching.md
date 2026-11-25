# FR-C · Qualification Matching

> [← Overview](Overview) · Status: design draft

| Traces to | |
|---|---|
| Requirement | **FR-C** |
| Feature | Features-C: Qualification Matching |
| Use case | UC-03 View Qualification Match |
| User story | US-5 |
| NFRs | NFR-U2, NFR-S2 |
| Depends on | FR-B (parsed qualifications), [S.2](Supporting-Functions#s2-company-profile) (company profile) |

## Requirement

> **FR-C** — Cross-reference the team's company profile with parsed TOR qualification criteria to display eligibility/disqualification status, including which specific criteria fail. *(SRS §6.1)*

### Breakdown

| Clause | Text | Covered by |
|---|---|---|
| FR-C.1 | Use the team's company profile | [C.1](#c1-profile-readiness) |
| FR-C.2 | Cross-reference against parsed qualification criteria | [C.2](#c2-criterion-evaluation) |
| FR-C.3 | Display eligibility / disqualification status | [C.3](#c3-eligibility-result-and-gap-view) |
| FR-C.4 | Show which specific criteria fail (gap analysis, Features-C) | [C.3](#c3-eligibility-result-and-gap-view) |
| UC-03 A1 | Profile incomplete → prompt to complete | [C.1](#c1-profile-readiness) |
| FR-A.4 | Eligibility status for list filtering | [C.4](#c4-fit-score-for-the-list) |

## Use case

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Team(["👤 Software Team"])

    subgraph FRC["FR-C Qualification Matching"]
        UC3(["UC-03 View qualification match"])
        PRO(["S.2 Maintain company profile"])
    end

    Team --- UC3
    Team --- PRO
```

UC-03 needs a profile (precondition), so it **includes** a readiness check against S.2.

## Sub-features

### C.1 Profile readiness

**Satisfies:** FR-C.1 · UC-03 A1 · NFR-U2

```text
profile = find profile of current user          # only own profile (NFR-S2)
if not profile or missing required fields:
    return { status: "profile_incomplete", missing: [...] }
    # UI: "Complete your profile" with a direct link (S.2)
```

### C.2 Criterion evaluation

**Satisfies:** FR-C.2

One evaluator per qualification type (Strategy pattern), so new types can be added without touching the others.

```text
for q in tor.qualifications (skip standard boilerplate):
    switch q.type:
        contract_value     → pass if profile.maxPastContract >= q.minValue
        company_age        → pass if profile.age >= q.minValue
        registered_capital → pass if profile.capital >= q.minValue
        personnel          → compare staff counts by role
        tech_stack         → compare technology names
        otherwise          → unknown
    if q.confidence < 0.6: mark result lowConfidence   # from FR-B.3
```

Results are **pass / fail / unknown**. Unknown never counts as pass.

### C.3 Eligibility result and gap view

**Satisfies:** FR-C.3 · FR-C.4

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/tor/:id/match` | Status + per-criterion results |

```text
status =
    any mandatory "fail"    → "ineligible"
    any mandatory "unknown" → "incomplete"
    else                    → "eligible"

for each failed criterion:
    gap = required − profile value       # e.g. "needs ฿2,000,000 more past-contract value"
```

```json
{
  "status": "ineligible",
  "criteria": [
    { "text": "Past contract ≥ ฿5,000,000", "result": "fail", "required": 5000000, "yours": 3000000, "gap": 2000000 },
    { "text": "Registered capital ≥ ฿1,000,000", "result": "pass" }
  ]
}
```

Failing criteria are listed first, each with its gap and a plain reason (NFR-U2).

### C.4 Fit score for the list

**Satisfies:** FR-A.4 (via [A.3](FR-A-Discovery-and-Search#a3-eligibility-filter))

The same matcher runs for each row on a search page and returns `status` + a 0–1 score for the card badge and the eligibility filter.

## Sequence — UC-03

```mermaid
sequenceDiagram
    actor U as Software Team
    participant API as Backend
    participant DB as MongoDB
    participant M as Matcher

    U->>API: GET /api/tor/:id/match
    API->>DB: Load own profile + TOR
    alt Profile incomplete
        API-->>U: profile_incomplete + missing fields
    else Profile ready
        API->>M: match(profile, qualifications)
        M-->>API: status + per-criterion + gaps
        API-->>U: Eligibility view
    end
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o| COMPANY_PROFILE : owns
    COMPANY_PROFILE ||--o{ PAST_CONTRACT : has
    COMPANY_PROFILE {
        string companyName
        number companyAge
        number registeredCapital
        array techStacks
        array personnel
    }
    PAST_CONTRACT {
        string description
        number value
        number year
    }
```

`MatchResult` is computed on request and never stored, because the profile and the TOR can both change.

## Design decisions

| Decision | Traces to |
|---|---|
| Unknown ≠ pass | FR-C.3 |
| Low-confidence criteria are flagged in the result | FR-B.3 → FR-C.2 |
| Gap shown as an amount, not just "fail" | FR-C.4 |
| Users only ever match against their own profile | NFR-S2 |

## Open questions

- How to compare "similar past work" text (keyword overlap first?).
- Score weights for C.4 need tuning with real users.
