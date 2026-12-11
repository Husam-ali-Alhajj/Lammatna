# 4. Authentication and Authorization

## Summary

| Mechanism | Detail |
|---|---|
| Passwords | **Argon2** hashing |
| Sign-up | Two steps: account details → **6-digit SMS code** (10-minute expiry, max 5 attempts) |
| Access token | JWT, **15 minutes**, sent as `Authorization: Bearer` |
| Refresh token | Random opaque token, **7 days**, in an `httpOnly`, `SameSite=Strict`, `Secure` (in production) cookie scoped to `/api/auth` |
| Refresh storage | Only the **SHA-256 hash** is stored, so a database leak doesn't expose usable tokens |
| Rotation | Every refresh **revokes** the old token and issues a new one |
| Rate limits | Login 5 per 15 min (IP + email) · Register-start 3 per hour (IP + phone) · Register-verify 5 per 15 min |
| Headers | Helmet security headers, CORS restricted to the frontend origin |

## Registration (two-step, phone-verified)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant API
    participant DB as PostgreSQL
    participant SMS as SMS provider

    U->>API: POST /auth/register/start {email, phone, password}
    API->>API: rate limit (IP + phone)
    API->>DB: email / phone already used?
    API->>API: argon2.hash(password), generate 6-digit code
    API->>DB: store PhoneVerification (code, expiry, attempts=0)
    API->>SMS: send code
    API-->>U: 200 { registrationToken } (signed, 10 min)

    U->>API: POST /auth/register/verify {registrationToken, code}
    API->>API: verify token signature + expiry
    API->>DB: load verification, check attempts < 5
    alt wrong code
        API->>DB: attempts += 1
        API-->>U: 400 INVALID_OTP
    else correct code
        API->>DB: create User
        API->>DB: store hash(refreshToken)
        API-->>U: 201 { accessToken } + Set-Cookie: refreshToken
    end
```

**Why two steps?** The account row is only created after the phone number is proven. That stops
unverified or spam accounts from getting into the user table. The password hash is computed in step 1, so the
plaintext password never needs to be stored or sent again.

## Login and token refresh (with rotation)

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant API
    participant DB as PostgreSQL

    C->>API: POST /auth/login {email, password}
    API->>DB: find user
    API->>API: argon2.verify()
    API->>DB: insert RefreshToken {sha256(token), expiresAt}
    API-->>C: { accessToken (15m) } + httpOnly cookie (7d)

    Note over C: ...access token expires...

    C->>API: POST /auth/refresh (cookie sent automatically)
    API->>DB: find by sha256(cookie)
    alt missing / revoked / expired
        API-->>C: 401 INVALID_REFRESH_TOKEN + clear cookie
    else valid
        API->>DB: set revokedAt = now (old token)
        API->>DB: insert new hashed token
        API-->>C: { new accessToken } + new cookie
    end

    C->>API: POST /auth/logout
    API->>DB: revoke token
    API-->>C: 200 + clear cookie
```

**Design notes**
- The access token is short-lived and never stored server-side, so most requests don't need a DB lookup to authenticate.
- The refresh cookie is invisible to JavaScript (`httpOnly`), which reduces the impact of XSS. `SameSite=Strict` and
  the narrow `/api/auth` path reduce CSRF exposure and stop the cookie from being sent with every request.
- Rotation makes a stolen refresh token single-use: after the real client refreshes, the stolen copy is already revoked.

## Authorization: middleware chain

```mermaid
flowchart LR
    Req[Request] --> RA{requireAuth<br/>valid JWT?}
    RA -- no --> E401[401]
    RA -- yes --> Which{route type}
    Which -- admin --> AD{requireAdmin<br/>role = ADMIN in DB?}
    Which -- match --> MC{requireMatchCreator<br/>match.creatorId = user?}
    Which -- user --> H[Handler]
    AD -- no --> E403[403]
    MC -- no --> E403
    MC -- missing --> E404[404]
    AD -- yes --> H
    MC -- yes --> H
```

| Guard | Checks | Used for |
|---|---|---|
| `requireAuth` | Valid, unexpired access token; attaches `userId` | Every non-public route |
| `requireAdmin` | Reads the user's **role from the database** on each request | Content management, wallet adjustments, submission review |
| `requireMatchCreator` | The match exists and its `creatorId` matches the caller | Every route that reads or changes a match |
| `requireHiveSession` | Signed, role-scoped session cookie (referee / team A / team B) for one match | Hive gameplay from phones |

The admin role is **checked against the database, not trusted from the token**, so taking away someone's admin
rights works immediately instead of after the token expires. No API endpoint can grant the admin role.

## Hive guest access

Hive players join from their phones without an account:

1. The match creator gets **one-time join links** (referee, team A, team B). The tokens are stored as SHA-256 hashes.
2. Opening a link swaps the token for a **role-scoped signed cookie** (`hive_session_<role>`). The referee token is single-use.
3. Every Hive action checks that the cookie's match and role allow the action.
