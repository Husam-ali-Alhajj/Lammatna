# 1. System Architecture

## Components

```mermaid
flowchart TB
    subgraph Clients
        HostUI["Host / referee screen"]
        AdminUI["Admin tools"]
        Phone["Player phones<br/>(Hive buzzers)"]
    end

    subgraph API["Express API (Node 22, TypeScript)"]
        direction TB
        MW["Middleware<br/>helmet · cors · rate limits · auth · uploads"]
        Routes["Route modules (12)"]
        Services["Services<br/>(business logic)"]
        Socket["Socket.IO server<br/>(broadcasts only)"]
        MW --> Routes --> Services
        Services --> Socket
    end

    HostUI -- "HTTPS + Bearer JWT" --> MW
    AdminUI -- "HTTPS + Bearer JWT" --> MW
    Phone -- "HTTPS + role cookie" --> MW
    Socket -- "state updates" --> Phone
    Socket -- "state updates" --> HostUI

    Services -- "Prisma ORM" --> PGB["PgBouncer<br/>transaction pooling"]
    PGB --> PG[("PostgreSQL 16")]
    Services -- "S3 SDK v3" --> R2[("Cloudflare R2<br/>category images, avatars")]
    Services -. "OTP" .-> SMS["SMS provider<br/>(pluggable)"]
```

## Layering

The codebase uses a deliberately thin layering: **Routes → Services → Prisma**.

| Layer | Responsibility | Rules |
|---|---|---|
| **Routes** | HTTP only: parse and validate input, choose middleware, map domain errors to status codes | No database access, no game rules |
| **Services** | Business logic: game rules, scoring, transactions, side effects | Accept a transaction client when called inside a lock |
| **Data access** | Prisma Client (one shared instance) | No second `PrismaClient`, so the connection pool isn't doubled |

There is **no controller layer**. For an API this size, routes stay small enough that a separate controller
would only add indirection.

### Error convention

Services throw errors with stable, machine-readable codes (`TILE_NOT_OPEN`, `INSUFFICIENT_COINS`,
`MATCH_ALREADY_STARTED`, …). Each route keeps an explicit list of the codes it knows and maps them to
`400/404/409`. Anything unknown goes to a final error handler and becomes a `500` with no internal details.

```json
{ "error": "TILE_NOT_OPEN" }
```

## Request lifecycle: a team answers a tile

```mermaid
sequenceDiagram
    autonumber
    participant UI as Host UI
    participant R as Route
    participant A as requireAuth + requireMatchCreator
    participant S as Service
    participant DB as PostgreSQL

    UI->>R: POST /api/matches/:id/resolve
    R->>A: verify JWT, load match, check creator
    A-->>R: ok
    R->>S: resolveTile(matchId, tileId, outcome)
    S->>DB: BEGIN
    S->>DB: SELECT id FROM matches WHERE id=$1 FOR UPDATE
    S->>DB: read boardState (JSON)
    Note over S: apply rules: points, streaks,<br/>speed bonus from server timestamps
    S->>S: finalizeBoardStateUpdate()<br/>all tiles resolved? → winner, bracket
    S->>DB: UPDATE matches SET boardState, status
    S->>DB: COMMIT
    S-->>R: updated tile + scores
    R-->>UI: 200 OK
```

## Folder structure (backend)

```
src/
├── index.ts              app bootstrap, middleware, router mounting, error handler (mounted last)
├── lib/                  shared Prisma client, object-storage client
├── middleware/           requireAuth, requireAdmin, requireMatchCreator, requireHiveSession,
│                         rate limits, upload + file-signature validation
├── routes/               one router per domain (auth, match, content, wallet, ...)
├── services/
│   ├── auth/             registration, login, token rotation, SMS
│   ├── board/            Classical / Ladder board generators, tile resolution rules
│   ├── match/            match creation, locking, completion, results, randomiser draws
│   ├── feud/ fourPics/   mini-game state machines
│   ├── hive/             real-time buzzer mode (grid, tokens, win detection)
│   └── championshipModes/  per-mode tournament adapters
├── sockets/              Socket.IO wiring
└── type/                 shared TypeScript types for board-state JSON
prisma/
├── schema.prisma         24 models
└── migrations/           28 versioned SQL migrations
```
