# Traceability Matrix

> [← Overview](Overview) · Source: **SRS v1.2 (condensed)**

Use this page to go **forward** (SRS → design) or **backward** (design → SRS). Every wiki section, board task and PR should name one of these IDs.

## 1. Forward: FR → design

| FR | Clause | Sub-feature | Use case | User story | API | Data |
|---|---|---|---|---|---|---|
| FR-A | FR-A.1 Ingested listings | [A.1](FR-A-Discovery-and-Search#a1-tor-ingestion) | UC-01 | US-2 | pipeline job | `tors` |
| | FR-A.2 Search | [A.2](FR-A-Discovery-and-Search#a2-search-filter-and-sort) | UC-01 | US-2 | `GET /api/tor` | `tors` |
| | FR-A.3 Filter (agency, budget, tech, date) | [A.2](FR-A-Discovery-and-Search#a2-search-filter-and-sort) | UC-01 | US-2 | `GET /api/tor` | `tors` |
| | FR-A.4 Filter by eligibility | [A.3](FR-A-Discovery-and-Search#a3-eligibility-filter) + [C.4](FR-C-Qualification-Matching#c4-fit-score-for-the-list) | UC-01 | US-2 | `GET /api/tor?eligibility=` | computed |
| | FR-A.5 Sort | [A.2](FR-A-Discovery-and-Search#a2-search-filter-and-sort) | UC-01 | US-2 | `GET /api/tor?sort=` | `tors` |
| FR-B | FR-B.1 Parse with external LLM | [B.1](FR-B-Parsing-and-Detail-View#b1-document-preparation), [B.2](FR-B-Parsing-and-Detail-View#b2-llm-extraction) | UC-02 | US-1 | pipeline job | `tors.parsed` |
| | FR-B.2 Four standard fields | [B.2](FR-B-Parsing-and-Detail-View#b2-llm-extraction), [B.4](FR-B-Parsing-and-Detail-View#b4-tor-detail-view) | UC-02 | US-1 | `GET /api/tor/:id` | `tors.parsed` |
| | FR-B.3 Confidence per field | [B.2](FR-B-Parsing-and-Detail-View#b2-llm-extraction), [B.3](FR-B-Parsing-and-Detail-View#b3-validation), [B.4](FR-B-Parsing-and-Detail-View#b4-tor-detail-view) | UC-02 | US-1 | `GET /api/tor/:id` | `tors.parsed` |
| FR-C | FR-C.1 Use company profile | [C.1](FR-C-Qualification-Matching#c1-profile-readiness) + [S.2](Supporting-Functions#s2-company-profile) | UC-03 | US-5 | `/api/profile` | `company_profiles` |
| | FR-C.2 Cross-reference criteria | [C.2](FR-C-Qualification-Matching#c2-criterion-evaluation) | UC-03 | US-5 | `GET /api/tor/:id/match` | computed |
| | FR-C.3 Eligibility status | [C.3](FR-C-Qualification-Matching#c3-eligibility-result-and-gap-view) | UC-03 | US-5 | `GET /api/tor/:id/match` | computed |
| | FR-C.4 Which criteria fail | [C.3](FR-C-Qualification-Matching#c3-eligibility-result-and-gap-view) | UC-03 | US-5 | `GET /api/tor/:id/match` | computed |
| FR-D | FR-D.1 Evaluate clauses | [D.2](FR-D-Red-Flag-Detection#d2-rule-engine) | UC-04 | US-19 | rule engine | `tors.redFlags` |
| | FR-D.2 Public-hearing phase | [D.1](FR-D-Red-Flag-Detection#d1-public-hearing-gate) | UC-04 | US-19 | `GET /api/tor/:id/red-flags` | `tors.phase` |
| | FR-D.3 Reason per flag | [D.3](FR-D-Red-Flag-Detection#d3-flag-presentation) | UC-04 | US-19 | `GET /api/tor/:id/red-flags` | `tors.redFlags` |
| | FR-D.4 Recommended action | [D.3](FR-D-Red-Flag-Detection#d3-flag-presentation) | UC-04 | US-19 | `GET /api/tor/:id/red-flags` | `tors.redFlags` |

Clause IDs (FR-A.1 …) split one SRS sentence into checkable parts. The SRS itself defines only FR-A to FR-D.

## 2. Backward: design → SRS

Every sub-feature traces to at least one SRS item. None is orphaned.

| Sub-feature | Traces to |
|---|---|
| A.1 TOR ingestion | FR-A.1, NFR-M1, NFR-LG1 |
| A.2 Search, filter and sort | FR-A.2, FR-A.3, FR-A.5, NFR-LO1 |
| A.3 Eligibility filter | FR-A.4 |
| A.4 Result list and empty state | UC-01 step 3, UC-01 A1, NFR-U1 |
| A.5 Side-by-side comparison | Section1.2 scope only|
| B.1 Document preparation | FR-B.1, NFR-P2 |
| B.2 LLM extraction | FR-B.1, FR-B.2, FR-B.3, NFR-P3 |
| B.3 Validation | FR-B.3 |
| B.4 TOR detail view | FR-B.2, FR-B.3, UC-02, UC-02 A1, NFR-P1, NFR-LO1 |
| B.5 Correction and review | Section8.2 Assumption #2 |
| C.1 Profile readiness | FR-C.1, UC-03 A1, NFR-U2 |
| C.2 Criterion evaluation | FR-C.2 |
| C.3 Eligibility result and gap view | FR-C.3, FR-C.4 |
| C.4 Fit score for the list | FR-A.4 |
| D.1 Public-hearing gate | FR-D.2 |
| D.2 Rule engine | FR-D.1 |
| D.3 Flag presentation | FR-D.3, FR-D.4, UC-04 A1 |
| D.4 Feedback hand-off | UC-04 step 3 |
| S.1 Authentication | NFR-S1, NFR-S3 |
| S.2 Company profile | NFR-S2, NFR-U3, NFR-PD1 |
| S.3 Bookmarks and reminders | NFR-U3, §1.2 scope |
| S.4 Source hand-off | Section1.2 scope |
| S.5 Admin, categories, health | NFR-PD4, §3 admin concerns |
| S.6 PDPA self-service | NFR-PD1 – NFR-PD4 |

## 3. NFR coverage

| NFR | Where it is addressed |
|---|---|
| NFR-P1 Loading indicator while parsing | B.4 |
| NFR-P2 Parse as soon as scraping completes | B.1 |
| NFR-P3 50 concurrent users, queue-based | B.2 job queue, [Overview §7](Overview#7-architecture) |
| NFR-S1 Authentication first | S.1 |
| NFR-S2 Own records only | S.2, C.1 |
| NFR-S3 HTTPS / TLS | S.1, Overview Section7 |
| NFR-PD1 Consent + privacy notice | S.6, S.2 |
| NFR-PD2 Access, export, delete | S.6 |
| NFR-PD3 Retention + minimisation | S.6 |
| NFR-PD4 Log access to personal data | S.6, S.5 |
| NFR-U1 Responsive design | A.4 (all screens) |
| NFR-U2 First-time match without docs | C.1, C.3 |
| NFR-U3 Common actions in ≤ 2 interactions | S.2, S.3 |
| NFR-A1 Reliable store / retrieve | B.2, Overview §8 |
| NFR-SC1 1,000 users / 2,000 TORs | Overview Section7 |
| NFR-CO1 Latest two browser versions | Frontend (not feature-specific) |
| NFR-M1 Per-source scraper adapters | A.1 |
| NFR-LO1 Thai/English, Buddhist Era, ฿ | A.2, B.4 |
| NFR-LG1 robots.txt + rate limiting | A.1 |

## 4. Gaps

| Item | Status | Suggested fix |
|---|---|---|
| Side-by-side comparison (A.5) | In SRS scope Section 1.2, no FR | Add to FR-A in the SRS, or mark A.5 as stretch |
| Notifications (in-app / email) | In SRS Section2.1 "what it does", no FR or supporting function | Keep only as S.3 deadline reminders, or add to Section 4.2 |
| Data correction (B.5) | Only an assumption mitigation (Section 8.2) | Accept, or add a clause to FR-B |
| Red-flag rule set (D.2) | Open Issue #3 | Workshop before D.2 development |

## 5. SRS consistency notes

Found while tracing; worth fixing in the next SRS revision.

| Where | Issue |
|---|---|
| §4.1 intro | Says "five capabilities" and refers to "Section 4 / 7 / 6"; there are four features, and FRs are in Section 6, UCs in Section 5 |
| UC-01 step 4 | Points to UC-03 for TOR details; details are UC-02 |
| UC-02 step 3 | Points to UC-04 (match) and UC-05 (red flags); they are UC-03 and UC-04 |
| UC-04 step 3 | Points to UC-08 (feedback), which is not defined |
| §6.1 note | Says supporting functions are covered by "Section 8"; NFRs are §7 |

## 6. Keeping it traceable

- **Board labels:** every task carries one label: `FR-A`, `FR-B`, `FR-C`, `FR-D` or `Support`.
- **Task title:** starts with the sub-feature ID, e.g. `[C.3] Show gap per failing criterion`.
- **Task body:** links the wiki section, e.g. `FR-C-Qualification-Matching#c3-eligibility-result-and-gap-view`.
- **PR:** "Closes #issue", so code → task → sub-feature → FR is one click each way.
- **Wiki change:** when an FR changes in the SRS, update its page's breakdown table and this matrix in the same commit.
