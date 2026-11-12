# F1 · Authentication & Roles

> [← System Overview](Overview) · Main code: `backend/src/auth/`, `backend/src/middleware/auth.ts`, `backend/src/routes/auth.routes.ts`, `frontend/components/providers/AuthProvider.tsx`

## Purpose

Authenticate users with their Google account, issue a JWT that the frontend sends with every API call, and control permissions with a three-role model.

| Role | Can do |
|---|---|
| `user` | Search TORs, manage company profile, bookmark, receive notifications |
| `admin` | Everything a user can + suspend/ban/reinstate users, read logs, review data, set roles to `admin`/`user` only |
| `developer` | Everything an admin can + set any role including `developer`; cannot be suspended through the admin panel |

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Guest(["👤 Guest"])
    User(["👤 User"])

    subgraph F1["F1 Authentication & Roles"]
        UC1(["Sign in with Google"])
        UC2(["View own identity /me"])
        UC3(["Sign out"])
    end

    Google[["Google OAuth"]]

    Guest --- UC1
    User --- UC2
    User --- UC3
    UC1 --- Google
```

| Use case | Main flow | Alternative flow |
|---|---|---|
| Sign in | Click button → Google → callback → create/update User → issue JWT → store in `localStorage` | Account suspended/banned → back to `/login?error=auth_failed` |
| Auto-promote to developer (extends *Sign in*) | Email listed in `ADMIN_EMAILS` → role set to `developer` at sign-in | Only for bootstrapping the first admin; afterwards roles are managed in [F8](F8-Admin-and-Monitoring) |
| Sign out | `logout()` removes the token from `localStorage` | — (no server-side token revocation) |

## API

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/api/auth/google` | Public | Start OAuth (scopes `profile`, `email`) |
| GET | `/api/auth/google/callback` | Public | Issue JWT, redirect to `FRONTEND_URL/callback?token=...` |
| GET | `/api/auth/me` | Sign-in | Return the JWT payload `{ id, email, name, role, status }` |

### Middleware used by other features

| Function | What it does | Response on failure |
|---|---|---|
| `authenticate` | Reads `Authorization: Bearer`, verifies JWT, sets `req.user` | 401 missing/expired, 403 status suspended/banned |
| `requireRole(...roles)` | Checks `req.user.role` is in the list | 403 |
| `requireAdmin` / `requireDeveloper` | Shorthands for `requireRole` | 403 |
| `requireConsent(purpose)` | Checks the latest consent record (see [F9](F9-PDPA)) | 403 |

## Sequence diagrams

### Sign in with Google

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant FE as Frontend
    participant BE as /api/auth
    participant PP as Passport GoogleStrategy
    participant G as Google
    participant DB as users

    U->>FE: Click "Sign in with Google"
    FE->>BE: Redirect GET /api/auth/google
    BE->>G: Redirect to consent screen
    U->>G: Approve
    G->>BE: GET /google/callback?code=...
    BE->>PP: passport.authenticate("google")
    PP->>G: Exchange code for profile
    G-->>PP: googleId, email, name, photo
    PP->>DB: User.findOne({ googleId })
    alt New user
        PP->>DB: User.create(role = user, or developer if in ADMIN_EMAILS)
    else Suspended or banned
        PP-->>BE: done(null, false)
        BE-->>FE: Redirect /login?error=auth_failed
    else Existing active user
        PP->>DB: lastLoginAt = now (promote if in ADMIN_EMAILS)
    end
    PP-->>BE: AuthUser
    BE->>BE: jwt.sign(payload, JWT_SECRET, JWT_EXPIRY = 7d)
    BE-->>FE: Redirect /callback?token=JWT
    FE->>FE: setToken() into localStorage
    FE->>BE: GET /api/auth/me
    BE-->>FE: { data: AuthUser }
    FE-->>U: Go to /procurement
```

### Permission check on a normal request

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant A as authenticate
    participant R as requireRole
    participant H as Route handler

    FE->>A: Request + Bearer JWT
    alt Header missing or verify fails
        A-->>FE: 401 UNAUTHORIZED
    else payload.status is suspended/banned
        A-->>FE: 403 FORBIDDEN
    else OK
        A->>R: req.user = payload
        alt Role not allowed
            R-->>FE: 403 FORBIDDEN
        else Allowed
            R->>H: next()
            H-->>FE: 200 { data }
        end
    end
```

## Class diagram

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
classDiagram
    direction TB

    class AuthProvider {
        <<frontend>>
        -user AuthUser
        -loading boolean
        +signOut()
        +refreshUser()
    }
    class AdminGuard {
        <<frontend>>
    }
    class ApiClient {
        <<frontend>>
        +getToken()
        +setToken(token)
        +clearToken()
        +loginWithGoogle()
        +logout()
        +getCurrentUser()
    }
    class AuthRoutes {
        <<router>>
        +GET /google
        +GET /google/callback
        +GET /me
    }
    class AuthMiddleware {
        <<middleware>>
        +authenticate(req, res, next)
        +requireRole(...roles)
        +requireAdmin
        +requireDeveloper
        +requireConsent(purpose)
    }
    class GoogleStrategy {
        <<passport>>
        +verify(accessToken, refreshToken, profile, done)
    }
    class AuthUser {
        <<interface>>
        +id string
        +email string
        +name string
        +role user|admin|developer
        +status UserStatus
    }
    class Env {
        <<config>>
        +JWT_SECRET
        +JWT_EXPIRY
        +ADMIN_EMAILS
        +GOOGLE_CLIENT_ID
        +FRONTEND_URL
    }
    class User {
        <<model>>
    }

    AdminGuard ..> AuthProvider : useAuth()
    AuthProvider ..> ApiClient
    ApiClient ..> AuthRoutes : HTTP
    AuthRoutes ..> GoogleStrategy
    AuthRoutes ..> Env
    AuthMiddleware ..> AuthUser : sets req.user
    GoogleStrategy ..> User
    GoogleStrategy ..> Env
```

## Data

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USERS |o--o{ USERS : "roleAssignedBy"
    USERS {
        ObjectId _id PK
        string googleId UK
        string email UK
        string name
        string avatarUrl
        string role "user | admin | developer"
        string status "pending | active | suspended | banned"
        boolean isVerified
        object notificationPrefs
        string locale "th | en"
        ObjectId roleAssignedBy FK
        date roleAssignedAt
        date lastLoginAt
        date deletedAt
    }
```

## Findings

| Issue | Impact | Suggested fix |
|---|---|---|
| `authenticate` reads `status` from the JWT, not from the database | A suspended or banned user keeps access until the token expires (7 days) | Check the database in the middleware, or use short-lived tokens with refresh |
| JWT passed in the query string on callback and stored in `localStorage` | Token can leak through browser history or logs, and is readable by any XSS | Use an httpOnly cookie |
| No server-side sign-out | A stolen token works until it expires | Per-user token version |
