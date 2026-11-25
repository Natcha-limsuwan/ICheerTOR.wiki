# Supporting Functions

> [← Overview](Overview) · Status: design draft

The SRS lists these as necessary but non-differentiating functions (§4.2). They have **no FR of their own**; each traces to the NFRs that constrain it and to the FR it supports.

| ID | Function (SRS §4.2) | Traces to | Supports |
|---|---|---|---|
| [S.1](#s1-authentication) | Authentication | NFR-S1, NFR-S3 | All FRs |
| [S.2](#s2-company-profile) | Company Profile Management | NFR-S2, NFR-U3, NFR-PD1 | FR-C |
| [S.3](#s3-bookmarks-and-deadline-reminders) | Bookmarking + deadline reminders | NFR-U3 | FR-A, FR-D |
| [S.4](#s4-source-hand-off) | Source Hand-off | §1.2 scope | FR-B, FR-D |
| [S.5](#s5-admin-account-category-and-health) | Admin Account & Category Management | NFR-PD4, §3 admin concerns | FR-A, FR-B |
| [S.6](#s6-pdpa-self-service) | PDPA Self-Service | NFR-PD1 – NFR-PD4 | — |

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Team(["👤 Software Team"])
    Admin(["👤 Administrator"])

    subgraph SUP["Supporting functions"]
        S1(["S.1 Sign in with Google"])
        S2(["S.2 Manage company profile"])
        S3(["S.3 Bookmark + reminders"])
        S4(["S.4 Open source / official portal"])
        S6(["S.6 Consent, export, delete"])
        S5(["S.5 Manage users, categories, health"])
    end

    Google[["Google OAuth"]]

    Team --- S1
    Team --- S2
    Team --- S3
    Team --- S4
    Team --- S6
    Admin --- S5
    S1 --- Google
```

## S.1 Authentication

**Traces to:** NFR-S1 · NFR-S3

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/auth/google` → `/callback` | Sign in, issue JWT |
| GET | `/api/auth/me` | Current user |

```text
on google_callback(profile):
    user = find or create by googleId (role = user)
    if user suspended or banned → reject
    return JWT(user.id, role, 7 days)

middleware authenticate:  missing/invalid token → 401      # NFR-S1
middleware requireRole:   wrong role → 403
```

All traffic over HTTPS (NFR-S3).

## S.2 Company profile

**Traces to:** NFR-S2 · NFR-U3 · NFR-PD1 · **supports FR-C**

| Method | Path | Purpose |
|---|---|---|
| GET / POST / PUT | `/api/profile` | Own profile only |

Fields: company name, age, registered capital, past contracts (value, year), tech stack, personnel and certifications. Saving needs at most two interactions (NFR-U3). Consent is checked before the first save (NFR-PD1).

## S.3 Bookmarks and deadline reminders

**Traces to:** NFR-U3 · supports FR-A (save from list) and FR-D (hearing deadline)

| Method | Path | Purpose |
|---|---|---|
| GET / POST | `/api/bookmarks` | List / add (one per user per TOR) |
| DELETE | `/api/bookmarks/:id` | Remove own bookmark |

```text
daily job reminders():
    for bookmark where deadline or hearingEnd is in 3 days:
        if not reminded yet: notify(user, in-app + optional email)
```

## S.4 Source hand-off

**Traces to:** SRS §1.2 ("source transparency with outbound links") · used by B.4 and D.4

- Link to the original announcement on the source portal.
- Link to the official portal for bid submission / public-hearing feedback.
- Show which source the data came from.

No bid or feedback is submitted on the platform (out of scope).

## S.5 Admin account, category and health

**Traces to:** NFR-PD4 · SRS §3 (admin: scraper failure detection, parsing error rates)

| Method | Path | Purpose |
|---|---|---|
| GET / PATCH | `/api/admin/users` | List, approve, suspend users |
| GET / PUT | `/api/admin/categories` | Configure job categories used by A.1 |
| GET | `/api/admin/health` | Last scrape per source, parse failures, review queue size |
| GET | `/api/admin/logs` | Audit log of admin actions |

Every admin action writes an audit log entry.

## S.6 PDPA self-service

**Traces to:** NFR-PD1 · NFR-PD2 · NFR-PD3 · NFR-PD4

| Method | Path | Purpose | NFR |
|---|---|---|---|
| GET / POST | `/api/pdpa/consent` | Privacy notice + consent record (append-only) | PD1 |
| GET | `/api/pdpa/export` | Download own data as JSON | PD2 |
| POST | `/api/pdpa/delete` | Delete account and owned data | PD2 |

- Retention: a scheduled job removes data past its retention period; scraped TOR data keeps no personal fields (PD3).
- Access to personal data is logged (PD4).

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o| COMPANY_PROFILE : owns
    USER ||--o{ BOOKMARK : saves
    USER ||--o{ CONSENT : gives
    USER ||--o{ ACCESS_LOG : "subject of"
    USER {
        string googleId UK
        string email
        string role "user | admin"
        string status
    }
    BOOKMARK {
        ObjectId torId FK
        date remindedAt
    }
    CONSENT {
        string purpose
        boolean granted
        date createdAt
    }
    ACCESS_LOG {
        string actor
        string action
        date at
    }
```
