# F6 · Bookmarks & Notifications

> [← System Overview](Overview) · Main code: `backend/src/routes/bookmark.routes.ts`, `backend/src/routes/notification.routes.ts`, `backend/src/services/notification/`, `frontend/app/(dashboard)/bookmarks/`, `frontend/app/(dashboard)/alerts/`

## Purpose

Help users **follow** the projects they care about:

- **Bookmarks**: save a TOR for later, with a note.
- **Notifications**: an in-app inbox, plus email when enabled.
- **Match alerts**: when a new TOR matches a user's profile ([F5](F5-Vendor-Profile-and-Matching)), create a notification for them. The service is ready but not yet wired into the pipeline.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    User(["👤 User"])
    Op(["⚙️ Operator"])

    subgraph F6["F6 Bookmarks & Notifications"]
        UC1(["Bookmark / unbookmark a TOR"])
        UC2(["List bookmarks"])
        UC3(["Read notifications"])
        UC4(["Mark as read"])
        UC5(["Set notification channels"])
        UC6(["Send alerts for matching TORs"])
    end

    Mail[["SMTP"]]

    User --- UC1
    User --- UC2
    User --- UC3
    User --- UC4
    User --- UC5
    Op --- UC6
    UC6 --- Mail
```

*Send alerts* sends email only when the user's `notificationPrefs.email` is `true`.

| Use case | Main flow | Alternative flow |
|---|---|---|
| Bookmark | Click the icon on a card or detail page → `POST /api/bookmarks` | Already bookmarked → returns the existing one (200) instead of 201 |
| Read notifications | Open `/alerts` → `GET /notifications` + `GET /notifications/prefs` | — |
| Send alerts | After F4 reads a TOR → `evaluateAndAlertForTor` checks every user with a profile → creates notifications | Already alerted this user for this TOR → skip |

## API

### Bookmarks

| Method | Path | Body / Query | Description |
|---|---|---|---|
| GET | `/api/bookmarks` | `page`, `limit` | List with TOR data populated |
| GET | `/api/bookmarks/tor/:torRecordId` | — | Is this TOR bookmarked? |
| POST | `/api/bookmarks` | `{ torRecordId, notes? }` | Create (201) or return the existing one (200) |
| DELETE | `/api/bookmarks/:id` | — | Delete own bookmark (`{ deleted: true }` or 404) |

### Notifications

| Method | Path | Body / Query | Description |
|---|---|---|---|
| GET | `/api/notifications` | `unreadOnly`, `page`, `limit` | List |
| GET | `/api/notifications/unread-count` | — | `{ unreadCount }` for the TopBar badge |
| GET | `/api/notifications/prefs` | — | `{ inApp, email }` |
| PUT | `/api/notifications` | `{ inApp, email }` | Set channels |
| PATCH | `/api/notifications/:id/read` | — | Mark one as read |
| PATCH | `/api/notifications/read-all` | — | Mark all as read |

### Email configuration

`SMTP_HOST` (default `smtp.gmail.com`), `SMTP_PORT` (587), `SMTP_USER`, `SMTP_PASS`. Test with `scripts/test-email.ts`.

## Sequence diagrams

### Bookmark from the detail page

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as /procurement/[id]
    participant R as BookmarkRoutes
    participant DB as bookmarks

    FE->>R: GET /api/bookmarks/tor/:id
    R->>DB: findOne({ userId, torRecordId })
    R-->>FE: bookmarked? + bookmarkId
    U->>FE: Click bookmark icon
    alt Not bookmarked
        FE->>R: POST /api/bookmarks { torRecordId }
        R->>DB: findOne({ userId, torRecordId })
        alt Already exists
            R-->>FE: 200 existing
        else
            R->>DB: create (unique index userId + torRecordId)
            R-->>FE: 201
        end
    else Bookmarked
        FE->>R: DELETE /api/bookmarks/:bookmarkId
        R->>DB: findOneAndDelete({ _id, userId }) own bookmarks only
        R-->>FE: 200 { deleted: true } or 404
    end
```

### Alert users about a matching TOR

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant T as test-match-alert.ts
    participant A as TorMatchAlerter
    participant M as QualificationMatcher
    participant D as Dispatcher
    participant E as EmailSender
    participant DB as MongoDB
    participant SMTP as SMTP

    Op->>T: Run for a torId (not yet automatic after F4)
    T->>A: evaluateAndAlertForTor(torId, { minFitScore: 0.5 })
    A->>DB: TORRecord.findById
    A->>DB: User.find({ status: active, not deleted })
    loop Each user
        A->>DB: VendorProfile.findOne(userId)
        alt No profile
            A->>A: Skip
        else Has profile
            A->>M: matchQualifications()
            alt Not eligible and fitScore below 0.5
                A->>A: No alert
            else Match
                A->>DB: Notification.findOne(userId, torId, new_match)
                alt Already alerted
                    A->>A: Skip
                else First time
                    A->>D: dispatchNotification(type new_match)
                    D->>DB: Notification.create(inApp.sent = true)
                    opt prefs.email
                        D->>E: sendNotificationEmail()
                        E->>SMTP: Send
                        D->>DB: channels.email.sent / error
                    end
                    opt prefs.email and dispatcher email failed
                        A->>E: sendMatchAlertEmail()
                    end
                end
            end
        end
    end
    A-->>T: Summary: matched, notificationsCreated, emailsSent
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class BookmarksPage {
        <<frontend>>
    }
    class AlertsPage {
        <<frontend>>
    }
    class TopBar {
        <<frontend>>
        unread badge
    }
    class BookmarkRoutes {
        <<router>>
        +GET /
        +GET /tor/:torRecordId
        +POST /
        +DELETE /:id
    }
    class NotificationRoutes {
        <<router>>
        +GET /
        +GET /unread-count
        +GET /prefs
        +PUT /
        +PATCH /:id/read
        +PATCH /read-all
    }
    class TorMatchAlerter {
        <<service>>
        +evaluateAndAlertForTor(torId, options) TorMatchAlertSummary
    }
    class QualificationMatcher {
        <<service · F5>>
    }
    class Dispatcher {
        <<service>>
        +dispatchNotification(input) DispatchResult
    }
    class EmailSender {
        <<service>>
        -transport singleton
        +verifyEmailConnection()
        +sendEmail(payload) EmailResult
        +sendNotificationEmail(to, data)
        +sendMatchAlertEmail(data)
    }
    class Bookmark {
        <<model>>
    }
    class Notification {
        <<model>>
    }
    class User {
        <<model>>
    }

    BookmarksPage ..> BookmarkRoutes
    AlertsPage ..> NotificationRoutes
    TopBar ..> NotificationRoutes
    BookmarkRoutes ..> Bookmark
    NotificationRoutes ..> Notification
    NotificationRoutes ..> User
    TorMatchAlerter ..> Dispatcher
    TorMatchAlerter ..> QualificationMatcher
    TorMatchAlerter ..> EmailSender
    Dispatcher ..> Notification
    Dispatcher ..> User
    Dispatcher ..> EmailSender
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USERS ||--o{ BOOKMARKS : "userId"
    USERS ||--o{ NOTIFICATIONS : "userId"
    BOOKMARKS }o--|| TORRECORDS : "torRecordId"
    NOTIFICATIONS }o--o| TORRECORDS : "torRecordId"

    USERS {
        ObjectId _id PK
        object notificationPrefs "inApp default true, email default false"
    }
    TORRECORDS {
        ObjectId _id PK
    }
    BOOKMARKS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId torRecordId FK
        object reminderSent "submission, publicHearing"
        string notes "max 500"
        date createdAt
    }
    NOTIFICATIONS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId torRecordId FK
        string type "new_match | public_hearing | deadline | award | system"
        string title
        string body
        string linkUrl
        object channels "inApp.sent, inApp.readAt, email.sent, email.sentAt, email.error"
        date createdAt
    }
```

Indexes: `bookmarks { userId, torRecordId }` unique; `notifications { userId, createdAt }` and `{ userId, channels.inApp.readAt }`.

## Findings

| Issue | Impact |
|---|---|
| `TorMatchAlerter` is not called after F4 finishes a TOR | Users don't get automatic alerts yet |
| `Bookmark.reminderSent` and the `deadline` / `public_hearing` notification types exist, but no job sends deadline reminders | Reminders before bids close are not implemented |
| `PUT /api/notifications` writes `req.body` straight into `notificationPrefs` | Should accept only boolean `inApp` and `email` |
