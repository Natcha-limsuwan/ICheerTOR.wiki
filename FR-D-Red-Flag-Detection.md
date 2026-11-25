# FR-D · Unfair Terms ("Red Flag") Detection

> [← Overview](Overview) · Status: design draft

| Traces to | |
|---|---|
| Requirement | **FR-D** |
| Feature | Features-D: Unfair Terms ("Red Flag") Detection |
| Use case | UC-04 View Red Flags |
| User story | US-19 |
| Other SRS refs | §8.1 Open Issue #3 (rule set not yet defined) |
| Depends on | FR-A (phase), FR-B (parsed clauses), [S.4](Supporting-Functions#s4-source-hand-off) (official channel link) |

## Requirement

> **FR-D** — Evaluate parsed TOR clauses during the public-hearing phase and present, for each flagged clause, the reason it was flagged and a recommended action. *(SRS §6.1)*

### Breakdown

| Clause | Text | Covered by |
|---|---|---|
| FR-D.1 | Evaluate parsed TOR clauses | [D.2](#d2-rule-engine) |
| FR-D.2 | During the public-hearing phase | [D.1](#d1-public-hearing-gate) |
| FR-D.3 | Reason for each flagged clause | [D.3](#d3-flag-presentation) |
| FR-D.4 | Recommended action for each flagged clause | [D.3](#d3-flag-presentation) |
| UC-04 A1 | No flags → "No flags detected" | [D.3](#d3-flag-presentation) |
| UC-04 step 3 | User decides whether to submit feedback | [D.4](#d4-feedback-hand-off) |

## Use case

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Team(["👤 Software Team"])

    subgraph FRD["FR-D Red-Flag Detection"]
        UC4(["UC-04 View red flags"])
        FB(["D.4 Go to official feedback channel"])
    end

    Portal[["Official portal"]]

    Team --- UC4
    Team --- FB
    FB --- Portal
```

## Sub-features

### D.1 Public-hearing gate

**Satisfies:** FR-D.2

```text
if tor.phase == "public_hearing" and tor.parseStatus == "parsed":
    show red-flag panel with hearing deadline
else:
    show "Red flags are reviewed during the public hearing" (no action)
```

Phase comes from A.1. Rules are cheap, so they run after every parse; the gate controls what is shown.

### D.2 Rule engine

**Satisfies:** FR-D.1

Flags come from **fixed rules**, not from the LLM's opinion, so the same TOR always gets the same result and every flag can be explained.

```text
evaluate(tor):
    flags = []
    for rule in RULES:
        for clause in tor.clauses:
            if rule.matches(clause, tor):
                flags.add(rule.id, clause.text, clause.page,
                          rule.reason, rule.recommendedAction)
    return flags
```

Draft rules (to be confirmed — SRS Open Issue #3):

| Rule | Condition | Reason shown | Recommended action |
|---|---|---|---|
| Brand lock | Spec names a brand without "or equivalent" | Excludes other vendors | Ask to add "or equivalent" |
| High experience bar | Past-contract requirement > 50% of budget | Shuts out smaller teams | Ask to lower to the standard ratio |
| High penalty | Daily penalty > 0.20% | Above common practice | Ask for justification or a lower rate |

### D.3 Flag presentation

**Satisfies:** FR-D.3 · FR-D.4 · UC-04 A1

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/tor/:id/red-flags` | Flags with clause, page, reason, recommended action |

- Each flag: clause text, page in the TOR, **reason**, **recommended action**.
- No flags → "No flags detected".
- After an admin correction (B.5), flags are recomputed.

### D.4 Feedback hand-off

**Satisfies:** UC-04 step 3 · uses [S.4](Supporting-Functions#s4-source-hand-off)

A button opens the official public-hearing feedback channel, with the hearing deadline shown next to it. The platform does not submit feedback itself (out of scope).

## Sequence — UC-04

```mermaid
sequenceDiagram
    actor U as Software Team
    participant API as Backend
    participant DB as MongoDB
    participant R as Rule engine

    U->>API: GET /api/tor/:id/red-flags
    API->>DB: Load TOR
    alt Not in public hearing
        API-->>U: Hearing closed / not started
    else Public hearing
        API->>R: evaluate(clauses)
        R-->>API: Flags + reasons + actions
        API-->>U: Flag list or "No flags detected"
        U->>U: Decide → official feedback channel (D.4)
    end
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    TOR ||--o{ RED_FLAG : has
    RULE ||--o{ RED_FLAG : produces
    RED_FLAG {
        string ruleId FK
        string clauseText
        number page
        string reason
        string recommendedAction
    }
    RULE {
        string id PK
        string name
        string condition
        string reasonTemplate
        string actionTemplate
    }
```

## Design decisions

| Decision | Traces to |
|---|---|
| Rule-based, not LLM opinion | FR-D.3 (explainable reason) |
| Rules stored as data, so domain experts can tune them | Open Issue #3 |
| Panel gated by phase, not hidden data | FR-D.2 |

## Open questions

- SRS Open Issue #3: run workshops with procurement experts to fix the rule set before development.
- Should flags outside the hearing window still be visible as information?
