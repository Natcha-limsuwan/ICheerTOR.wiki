# F6 · Bookmarks & Notifications

> [← System Overview](Overview) · Status: design draft

## Goal

Help users follow projects: save TORs, and get alerts (in-app and optional email) when a new TOR matches their profile.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])
    Job(["⚙️ Scheduler"])

    subgraph F6["F6 Bookmarks & Notifications"]
        UC1(["Bookmark a TOR"])
        UC2(["View bookmarks"])
        UC3(["Read notifications"])
        UC4(["Choose channels"])
        UC5(["Alert matching users"])
    end

    Mail[["Email"]]

    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
    Job --- UC5
    UC5 --- Mail
```

## API sketch

| Method | Path | Purpose |
|---|---|---|
| GET / POST | `/api/bookmarks` | List / add |
| DELETE | `/api/bookmarks/:id` | Remove |
| GET | `/api/notifications` | Inbox |
| PATCH | `/api/notifications/:id/read` | Mark read |
| PUT | `/api/notifications/prefs` | `{ inApp, email }` |

## Flow

```text
after F4 completes a TOR:
    for user in active users with a profile:
        result = match(user.profile, tor)          # from F5
        if result.eligible or result.fitScore >= 0.5:
            if not already notified(user, tor):
                create notification(user, tor, type = "new_match")
                if user.prefs.email: send email

POST /api/bookmarks { torId }:
    if already bookmarked → return existing
    create bookmark(user, torId)
```

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    T["TOR completed<br/>(F4)"] --> M["Match each user<br/>(F5)"]
    M --> C{"Good match?"}
    C -->|no| X["Skip"]
    C -->|yes| N["Create notification"]
    N --> E{"Email on?"}
    E -->|yes| S["Send email"]
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o{ BOOKMARK : saves
    USER ||--o{ NOTIFICATION : receives
    BOOKMARK }o--|| TOR : refers
    NOTIFICATION }o--o| TOR : about
    BOOKMARK {
        string notes
    }
    NOTIFICATION {
        string type "new_match | deadline"
        string title
        date readAt
    }
```

## Design decisions

- One bookmark per user per TOR (unique).
- Never notify the same user about the same TOR twice.
- Email is off by default.

## Open questions

- Add deadline reminders (e.g. 3 days before bids close)?
