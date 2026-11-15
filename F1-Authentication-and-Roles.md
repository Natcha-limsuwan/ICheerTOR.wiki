# F1 · Authentication & Roles

> [← System Overview](Overview) · Status: design draft

## Goal

Users sign in with their Google account. The backend issues a JWT that the frontend sends with every request. Access is controlled by role.

| Role | Can |
|---|---|
| `user` | Search TORs, manage own profile, bookmarks, notifications |
| `admin` | All of `user` + manage users, review data |
| `developer` | All of `admin` + assign any role |

## Use cases

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    Guest(["👤 Guest"])
    User(["👤 User"])

    subgraph F1["F1 Authentication & Roles"]
        UC1(["Sign in with Google"])
        UC2(["View my account"])
        UC3(["Sign out"])
    end

    Google[["Google OAuth"]]

    Guest --- UC1
    User --- UC2
    User --- UC3
    UC1 --- Google
```

## API sketch

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/auth/google` | Start Google sign-in |
| GET | `/api/auth/google/callback` | Google returns here → issue JWT |
| GET | `/api/auth/me` | Who am I |

## Flow

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Frontend
    participant BE as Backend
    participant G as Google

    U->>FE: Click "Sign in with Google"
    FE->>BE: /auth/google
    BE->>G: Redirect to consent
    G->>BE: Callback with profile
    BE->>BE: Find or create user, sign JWT
    BE-->>FE: Redirect with token
    FE->>FE: Save token
```

```text
on google_callback(profile):
    user = find user by googleId
    if not user:
        user = create user(role = "user", status = "active")
    if user.status in [suspended, banned]:
        reject sign-in
    token = sign_jwt(user.id, user.role, expires = 7 days)
    redirect to frontend with token

middleware authenticate(request):
    token = read "Authorization: Bearer"
    if token invalid → 401
    request.user = decode(token)

middleware requireRole(roles):
    if request.user.role not in roles → 403
```

## Data sketch

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
erDiagram
    USER {
        id id PK
        string googleId UK
        string email UK
        string name
        string role "user | admin | developer"
        string status "active | suspended | banned"
    }
```

## Design decisions

- **Google only** — no passwords to store or reset.
- **JWT (stateless)** — the API does not keep sessions.
- **First admin** — emails listed in an env variable become `developer` on first sign-in, so the team can bootstrap.

## Open questions

- Store the token in `localStorage` or an httpOnly cookie?
- When a user is suspended, should existing tokens stop working immediately (needs a DB check per request)?
