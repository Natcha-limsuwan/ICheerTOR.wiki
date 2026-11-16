# F5 · Vendor Profile & Matching

> [← System Overview](Overview) · Status: design draft

## Goal

Users describe their company once. For any TOR, the system answers:

1. **Can we bid?** → eligible / ineligible / incomplete
2. **How good a fit?** → a score from 0 to 100

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["User"])

    subgraph F5["F5 Vendor Profile & Matching"]
        UC1(["Create / edit company profile"])
        UC2(["Check eligibility for a TOR"])
    end

    User --- UC1
    User --- UC2
```

*Check eligibility* needs a profile first.

## API sketch

| Method | Path | Purpose |
|---|---|---|
| GET / POST / PUT | `/api/profile` | Read, create, update own profile |
| GET | `/api/tor/:id/match` | Match result for one TOR |

## Flow

```text
GET /api/tor/:id/match:
    profile = find profile of current user
    if not profile → 400 "create a profile first"
    tor = find TOR

    results = []
    for q in tor.qualifications (skip standard boilerplate):
        switch q.type:
            contract_value     → pass if profile.maxPastContract >= q.minValue
            company_age        → pass if profile.age >= q.minValue
            registered_capital → pass if profile.capital >= q.minValue
            personnel          → compare staff counts
            tech_stack         → compare technology names
            otherwise          → "unknown"
        results.add(q, status)

    eligibility =
        any mandatory "fail"    → "ineligible"
        any mandatory "unknown" → "incomplete"
        else                    → "eligible"

    fitScore = weighted average of experience, technology, staff, capacity, preference
    return { eligibility, fitScore, results }
```

```mermaid
sequenceDiagram
    actor U as User
    participant API as Backend
    participant M as Matcher

    U->>API: GET /api/tor/:id/match
    API->>API: Load profile and TOR
    API->>M: match(profile, qualifications)
    M-->>API: eligibility + score + per-item results
    API-->>U: Result with reasons
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o| VENDOR_PROFILE : owns
    VENDOR_PROFILE ||--o{ PAST_CONTRACT : has
    VENDOR_PROFILE {
        string companyName
        number companyAge
        number registeredCapital
        array techStacks
        number teamSize
    }
    PAST_CONTRACT {
        string description
        number value
        number year
    }
```

## Design decisions

- **"Unknown" never counts as "pass".** Telling a company it qualifies when we don't know is the worst mistake.
- **Computed on demand, not stored**, because profile and TOR can both change.
- **Alternative requirements** (A or B or C) count as one requirement.
- Reasons are shown in Thai so users understand *why*.

## Open questions

- Fit-score weights — need to tune with real users.
- How to match "similar past work" text? (keyword overlap first)
