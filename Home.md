# I Cheer TOR Wiki

**I Cheer TOR** (Bangkok Software Procurement Tracker) is a civic-tech platform that collects BMA software procurement announcements, parses each TOR with an LLM, checks a team's eligibility, and flags unfair terms during public hearing.

> Design blueprint based on **SRS v1.2**. Every page traces back to an SRS requirement.

## Start here

1. **[System Overview](Overview)** — problem, scope, architecture, data model
2. **Core requirements**

| FR | Page | Sub-features |
|---|---|---|
| FR-A | [TOR Discovery & Search](FR-A-Discovery-and-Search) | A.1 ingestion · A.2 search/filter/sort · A.3 eligibility filter · A.4 result list · A.5 comparison |
| FR-B | [Parsing & Detail View](FR-B-Parsing-and-Detail-View) | B.1 documents · B.2 LLM extraction · B.3 validation · B.4 detail view · B.5 corrections |
| FR-C | [Qualification Matching](FR-C-Qualification-Matching) | C.1 profile readiness · C.2 criterion evaluation · C.3 result + gaps · C.4 list score |
| FR-D | [Red-Flag Detection](FR-D-Red-Flag-Detection) | D.1 hearing gate · D.2 rule engine · D.3 presentation · D.4 feedback hand-off |

3. **[Supporting Functions](Supporting-Functions)** — S.1 auth · S.2 profile · S.3 bookmarks · S.4 source hand-off · S.5 admin · S.6 PDPA
4. **[Traceability Matrix](Traceability-Matrix)** — FR → sub-feature → UC → API → data, backward trace, NFR coverage, gaps

## Reading the IDs

| ID | Meaning | Example |
|---|---|---|
| `FR-A` … `FR-D` | SRS functional requirement | FR-C |
| `FR-C.3` | One clause of that requirement (wiki split) | "display eligibility status" |
| `C.3` | Sub-feature that implements it | Eligibility result and gap view |
| `S.2` | Supporting function (traces to NFRs) | Company profile |
| `UC-03`, `US-5`, `NFR-S2` | SRS use case, user story, non-functional requirement | |

Each page opens with a **Traces to** box, and each sub-feature states what it **Satisfies**.
