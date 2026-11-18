# F9 · PDPA

> [← System Overview](Overview) · Status: design draft

## Goal

Let users use their rights under Thailand's Personal Data Protection Act: give or withdraw consent, download their data, and delete their account.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])

    subgraph F9["F9 PDPA"]
        UC1(["Give / withdraw consent"])
        UC2(["Download my data"])
        UC3(["Delete my account"])
    end

    User --- UC1
    User --- UC2
    User --- UC3
```

## API sketch

| Method | Path | Purpose |
|---|---|---|
| GET / POST | `/api/pdpa/consent` | Read / record consent |
| GET | `/api/pdpa/export` | Download JSON of my data |
| POST | `/api/pdpa/delete` | `{ confirmEmail }` delete account |

## Flow

```text
POST /api/pdpa/consent { purpose, granted }:
    append consent record (never overwrite)

GET /api/pdpa/export:
    collect user, profile, bookmarks, corrections, consents, notifications
    hide internal ids
    return as downloadable JSON

POST /api/pdpa/delete { confirmEmail }:
    if confirmEmail != user.email → 400
    anonymise user (name, email)
    delete profile, bookmarks, notifications
    block future sign-in

middleware requireConsent(purpose):
    if latest consent for purpose is not granted → 403
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o{ CONSENT : gives
    CONSENT {
        string purpose
        boolean granted
        date createdAt
    }
```

## Design decisions

- **Collect as little as possible**: no PDFs stored, no bidder names or tax IDs from government data.
- **Consent history is append-only** for auditability.
- Delete requires retyping the email to avoid mistakes.

## Open questions

- Which purposes need consent (profile matching? email alerts?)
- Hard delete immediately or within 30 days?
