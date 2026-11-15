# F8 · Admin & Monitoring

> [← System Overview](Overview) · Status: design draft

## Goal

Give admins tools to manage users and roles, see an audit trail, and know whether the data pipeline is healthy.

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Admin(["👤 Admin"])
    Dev(["👤 Developer"])

    subgraph F8["F8 Admin & Monitoring"]
        UC1(["List / search users"])
        UC2(["Suspend, ban, reinstate"])
        UC3(["Change role"])
        UC4(["View audit log"])
        UC5(["View pipeline health"])
    end

    Admin --- UC1
    Admin --- UC2
    Admin --- UC4
    Admin --- UC5
    Dev --- UC3
```

## API sketch

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/admin/users` | List users |
| PATCH | `/api/admin/users/:id` | `{ action: suspend / ban / reinstate }` |
| PATCH | `/api/admin/users/:id/role` | `{ role }` |
| GET | `/api/admin/logs` | Audit log |
| GET | `/api/admin/pipeline/health` | Pipeline status |

## Flow

```text
PATCH /api/admin/users/:id { action, reason }:
    require role admin or developer
    target = find user
    if target.role == developer → 403
    target.status = new status for action
    write audit log(admin, target, action, before, after, reason)

PATCH /api/admin/users/:id/role { role }:
    if caller is admin and role == developer → 403
    if target == caller → 403          # cannot change own role
    update role; write audit log

GET /api/admin/pipeline/health:
    rss    = last successful poll time
    egp2   = last sync result
    ai     = count of pending / failed / stuck TORs
    problems = rules(rss too old in office hours, many failures, ...)
    return { status: ok | warning | error, problems }
```

## State: user status

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
stateDiagram-v2
    direction LR
    [*] --> active
    active --> suspended : suspend
    suspended --> active : reinstate
    active --> banned : ban
    banned --> active : reinstate
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER ||--o{ AUDIT_LOG : "performs / targeted"
    AUDIT_LOG {
        string action
        string reason
        string before
        string after
        date createdAt
    }
```

## Design decisions

- Every admin action writes an audit log.
- Developer accounts cannot be suspended from the admin panel.
- Health messages are in plain language so non-developers understand them.

## Open questions

- Should the health page alert someone (email/LINE) when the pipeline stops?
