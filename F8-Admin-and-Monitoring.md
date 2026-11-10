# F8 · Admin & Monitoring

> [← System Overview](Overview) · Main code: `backend/src/routes/admin.routes.ts`, `backend/src/services/pipeline-health.ts`, `backend/src/db/models/admin-action-log.ts`, `frontend/app/(admin)/`

## Purpose

Give administrators the tools to:

1. **Manage users**: approve, verify, suspend, ban, reinstate.
2. **Manage roles**: promote or demote (see the role table in [F1](F1-Authentication-and-Roles)).
3. **Audit**: every admin action is written to an audit log.
4. **Watch the pipeline**: a plain-language summary of whether the RSS poller, egp2 ingest and AI extraction are healthy.

UI status: `/admin`, `/admin/users` and `/admin/logs` have screens; pipeline health is API only.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Admin(["👤 Admin"])
    Dev(["👤 Developer"])

    subgraph F8["F8 Admin & Monitoring"]
        UC1(["Search and filter users"])
        UC2(["Approve / verify users"])
        UC3(["Suspend / ban / reinstate"])
        UC4(["Set role to admin or user"])
        UC6(["View audit log"])
        UC7(["View pipeline health"])
        UC5(["Set role to developer"])
    end

    Admin --- UC1
    Admin --- UC2
    Admin --- UC3
    Admin --- UC4
    Admin --- UC6
    Admin --- UC7
    Dev --- UC5
```

A Developer can do everything an Admin can. *Approve/verify*, *Suspend/ban/reinstate* and both *Set role* use cases **include** writing an audit log entry.

| Use case | Rules |
|---|---|
| Change user status | `action` must be `approve`, `verify`, `suspend`, `ban` or `reinstate`; developer accounts cannot be targeted |
| Change role | A developer may set `developer`/`admin`/`user`; an admin may set only `admin`/`user`; only a developer may change a developer; nobody can change their own role; setting the same role again → 400 |

## API

Every route goes through `authenticate` + `requireRole("admin", "developer")`.

| Method | Path | Body / Query | Description |
|---|---|---|---|
| GET | `/api/admin/users` | `status`, `role`, `q`, `page`, `limit` (default 50) | User list |
| PATCH | `/api/admin/users/:id` | `{ action, reason? }` | Change status |
| PATCH | `/api/admin/users/:id/role` | `{ role, reason? }` | Change role |
| GET | `/api/admin/logs` | `action`, `page`, `limit` | Audit log |
| GET | `/api/admin/pipeline/health` | — | Pipeline health snapshot |

### Example `/pipeline/health` response

```json
{
  "data": {
    "status": "warning",
    "checkedAt": "2026-11-10T06:00:00.000Z",
    "problems": [
      { "level": "warning", "stage": "rss", "message": "D0: เคยมีรอบที่รายการอาจหลุด 2 ครั้ง — ควรดึงถี่ขึ้น" },
      { "level": "warning", "stage": "extraction", "message": "AI อ่านไม่สำเร็จ 3 ฉบับ" }
    ],
    "rss": [{ "announceType": "B0", "lastSuccessAt": "...", "gaps": 0, "failures": 0 }],
    "rssCandidates": { "new": 2, "ingested": 140, "failed": 1 },
    "egp2LastJob": { "status": "completed", "startedAt": "...", "counts": { "fetched": 900, "created": 3 } },
    "extraction": { "byStatus": { "completed": 120, "pending": 8, "failed": 3 }, "waitingOpen": 5, "stuck": 0, "needsReview": 14, "needsCheck": 2 },
    "vertex7d": { "calls": 40, "failures": 2 }
  }
}
```

Numbers are illustrative; problem messages are in Thai for display. The shape follows `PipelineHealth extends PipelineSnapshot` in the code.

## Sequence diagrams

### Change a user's status

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant FE as /admin/users
    participant MW as authenticate + requireRole
    participant R as PATCH /api/admin/users/:id
    participant DB as MongoDB

    A->>FE: Select user, click Suspend, enter reason
    FE->>MW: PATCH { action: "suspend", reason }
    alt Not admin/developer
        MW-->>FE: 403
    else OK
        MW->>R: next()
        R->>R: Is action allowed?
        R->>DB: User.findById(id)
        alt Not found
            R-->>FE: 404
        else Target is a developer
            R-->>FE: 403
        else
            R->>DB: user.status = suspended, save()
            R->>DB: AdminActionLog.create(admin, target, action, previousStatus, newStatus, reason)
            R-->>FE: 200 user
        end
    end
```

### Change a role

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin or Developer
    participant R as PATCH /api/admin/users/:id/role
    participant DB as MongoDB

    A->>R: { role: "admin", reason }
    R->>R: allowedRoles = developer ? [developer, admin, user] : [admin, user]
    alt Role not allowed
        R-->>A: 400
    else
        R->>DB: User.findById(id)
        alt Target is developer and caller is not
            R-->>A: 403
        else Target is the caller
            R-->>A: 403 "Cannot change your own role"
        else Same role
            R-->>A: 400
        else
            R->>DB: role, roleAssignedBy, roleAssignedAt
            R->>DB: AdminActionLog.create(action = change_role, previousRole, newRole)
            R-->>A: 200
        end
    end
```

### View pipeline health

```mermaid
sequenceDiagram
    autonumber
    actor A as Admin
    participant R as GET /api/admin/pipeline/health
    participant PH as PipelineHealth
    participant DB as MongoDB

    A->>R: Open health view
    R->>PH: collectPipelineHealth(now)
    par
        PH->>DB: RssPollState (all feeds)
    and
        PH->>DB: RssCandidate counts by status
    and
        PH->>DB: Latest IngestJob (egp2)
    and
        PH->>DB: TORRecord counts by extractionStatus, needsReview, needsCheck
    and
        PH->>DB: ExtractionLog for the last 7 days
    end
    PH->>PH: assessHealth(snapshot, now), a pure function
    PH->>PH: overallLevel(problems)
    PH-->>R: { ...snapshot, status, problems, checkedAt }
    R-->>A: 200
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class AdminPages {
        <<frontend>>
        /admin, /admin/users, /admin/logs
    }
    class AdminGuard {
        <<frontend>>
    }
    class AdminRoutes {
        <<router>>
        +GET /users
        +PATCH /users/:id
        +PATCH /users/:id/role
        +GET /logs
        +GET /pipeline/health
    }
    class AuthMiddleware {
        <<middleware · F1>>
        +authenticate
        +requireRole(admin, developer)
    }
    class PipelineHealth {
        <<service>>
        +isOfficeHours(now) boolean
        +assessHealth(snapshot, now) HealthProblem[]
        +overallLevel(problems) HealthLevel
        +collectPipelineHealth(now) PipelineHealthResult
    }
    class PipelineHealthResult {
        <<interface>>
        +status ok|warning|error
        +problems HealthProblem[]
        +checkedAt Date
    }
    class PipelineSnapshot {
        <<interface>>
        +rss RssFeedSnapshot[]
        +rssCandidates
        +egp2LastJob
        +extraction
        +vertex7d
    }
    class HealthProblem {
        <<interface>>
        +level warning|error
        +stage rss|egp2|extraction
        +message string
    }
    class User {
        <<model>>
    }
    class AdminActionLog {
        <<model>>
    }
    class RssPollState {
        <<model>>
    }
    class RssCandidate {
        <<model>>
    }
    class IngestJob {
        <<model>>
    }
    class ExtractionLog {
        <<model>>
    }
    class TORRecord {
        <<model>>
    }

    AdminPages ..> AdminGuard
    AdminPages ..> AdminRoutes
    AdminRoutes ..> AuthMiddleware
    AdminRoutes ..> User
    AdminRoutes ..> AdminActionLog
    AdminRoutes ..> PipelineHealth
    PipelineHealth ..> PipelineHealthResult
    PipelineHealthResult --|> PipelineSnapshot
    PipelineHealthResult ..> HealthProblem
    PipelineHealth ..> RssPollState
    PipelineHealth ..> RssCandidate
    PipelineHealth ..> IngestJob
    PipelineHealth ..> ExtractionLog
    PipelineHealth ..> TORRecord
```

## State diagram: `User.status`

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> active : first sign-in
    pending --> active : approve
    active --> suspended : suspend
    suspended --> active : reinstate
    active --> banned : ban
    suspended --> banned : ban
    banned --> active : reinstate
```

`verify` does not change the status; it sets `isVerified = true`. A user who deletes their account in [F9](F9-PDPA) also becomes `banned`.

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USERS ||--o{ ADMINACTIONLOGS : "adminUserId / targetUserId"
    USERS |o--o{ USERS : "roleAssignedBy"

    USERS {
        ObjectId _id PK
        string role
        string status
        boolean isVerified
        ObjectId roleAssignedBy FK
        date roleAssignedAt
    }
    ADMINACTIONLOGS {
        ObjectId _id PK
        ObjectId adminUserId FK
        ObjectId targetUserId FK
        string action "approve | verify | suspend | ban | reinstate | delete_profile | change_role"
        string reason
        string previousStatus
        string newStatus
        string previousRole
        string newRole
        date createdAt
    }
```

## Pipeline health rules

| Stage | Warns when |
|---|---|
| rss | Never run, e-GP under maintenance, polls failing or silent too long in office hours, a window may have missed items, candidates failed to ingest |
| egp2 | No ingest history, latest ingest failed, stuck `running` for over 2 hours, latest ingest too old |
| extraction | Records stuck in `processing`, `failed` records, open projects waiting while the AI hasn't run lately, Vertex failures in the last 7 days |

Background: the RSS poller once stopped for 9 days in October 2026 without anyone noticing, and records once sat `failed` because of a teammate's misconfigured `.env`.

## Findings

| Issue | Impact |
|---|---|
| Suspended/banned users keep using their old JWT until it expires (see [F1](F1-Authentication-and-Roles)) | Suspension is not immediate |
| `delete_profile` is in the log enum but no route uses it | — |
| The `ban` branch re-checks for admin/developer even though the middleware already did | Redundant code, no behavioural effect |
