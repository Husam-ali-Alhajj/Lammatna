# 6. Technical Decisions

Architecture Decision Records (ADRs), summarised from the project's decision log. Each one lists the
context, the choice, and the trade-off we accepted.

---

## ADR-001: Thin layering: Routes → Services → Prisma
**Context.** A small team, a fast sprint pace, and a domain whose logic is mostly game rules.
**Decision.** No controller or repository layers by default. Routes handle HTTP and services hold the logic.
**Trade-off.** Fewer files and less indirection, but services depend on Prisma directly. That's acceptable
here because swapping the ORM isn't a realistic requirement.

## ADR-002: Live match state as a single JSON column
**Context.** Board state is nested (tiles → mini-game state), changes shape between modes, and is always
read and written as a whole.
**Decision.** Store it in `Match.boardState` (Postgres `jsonb`). Use relational tables only for data that
needs indexes, joins or constraints.
**Trade-off.** One lock protects everything, and new mini-games need no migration. In exchange, the JSON
structure isn't enforced by the database. We handle that with shared TypeScript types and tests.

## ADR-003: Pessimistic row locking (`SELECT … FOR UPDATE`)
**Context.** Concurrent buzzes and answers on the same match.
**Alternatives.** Optimistic concurrency with a version column and retries; an in-memory queue per match.
**Decision.** Use a transaction-scoped row lock plus checks on the current phase.
**Why.** Contention is limited to one match and is short. Locks are simple to reason about and keep working with
several API instances, which an in-memory queue wouldn't. A coding rule makes sure
**every call inside a lock uses the transaction client**, because using the global client would bypass the lock.

## ADR-004: PgBouncer in transaction-pooling mode with two connection URLs
**Context.** Many short transactions from the API can exhaust Postgres connections.
**Decision.** Runtime queries go through PgBouncer (`DATABASE_URL`). Migrations connect directly (`DIRECT_URL`).
**Trade-off.** Transaction pooling breaks session-level features such as prepared statements across transactions and
session-level advisory locks. Prisma is configured for PgBouncer, and migrations skip the pooler.

## ADR-005: REST for changes, Socket.IO for broadcasts
**Context.** Hive mode needs real-time updates on players' phones.
**Decision.** Every action is a REST call through the normal validation, authentication and locking path. After it
commits, the server broadcasts the new state over Socket.IO.
**Why.** One write path instead of two. The buzz race is decided by the database lock, not by socket timing,
and reconnecting clients just fetch a REST snapshot.

## ADR-006: Short-lived JWTs plus hashed, rotating refresh tokens
**Decision.** 15-minute stateless access tokens, and 7-day opaque refresh tokens stored as SHA-256 hashes and
rotated on every use, delivered in an `httpOnly` `SameSite=Strict` cookie.
**Why.** Most requests are verified without touching the database, revocation is still possible, a database
leak doesn't expose usable tokens, and rotation makes a stolen token single-use.

## ADR-007: Admin role checked in the database on every request
**Decision.** The role isn't trusted from the JWT payload. `requireAdmin` reads it from the database.
**Trade-off.** One extra query on admin routes, in return for removing admin rights instantly.

## ADR-008: The server owns every game clock
**Context.** Clients used to send `elapsedSeconds`, which could be faked (a negative value inflated the speed bonus).
**Decision.** The server stamps `startedAt` and `deadline` when a timer starts and checks every action against its own clock
(2-second tolerance). The referee's verdict is still trusted, because a human runs the room, but the timing isn't.

## ADR-009: Pluggable championship modes (adapter registry)
**Context.** Hive matches are created differently (letters, guest access tokens) from category-based modes.
**Decision.** Each mode implements a `ChampionshipModeAdapter` with `validateCreateChampionship()` and
`createMatchForBracket()`, registered in one place. The tournament service never branches on mode.
**Why.** Adding a mode means one adapter file and one line in the registry. The rejected alternative, `if (mode === …)`
branches, would add coupling with every new mode.

## ADR-010: Per-match frozen timer settings
**Decision.** Users can override default timers, within enforced min/max bounds. The effective settings are copied into
the match when it's created.
**Why.** Changing your profile never affects a match that's already running, and every mode reads timers from one place.

## ADR-011: Seen-question exhaustion warns and reuses, never blocks
**Decision.** Prefer questions the account hasn't seen. When none are left, reuse the ones seen longest ago and
return a warning.
**Alternative rejected.** A blocking "all questions seen" error that would force the host to pick another category.

## ADR-012: Publishing a question and paying for it are separate steps
**Decision.** Users submit **batches of exactly 3** questions. Approving one publishes it immediately. Coins are
granted **once per batch** by an admin, for an amount they choose, and only after every question in the batch has been reviewed.
**Why.** Admins decide the reward, and the "granted once" field makes double payment impossible.

## ADR-013: Validate uploads by file signature
**Decision.** Multer's MIME check (reported by the client) is only a first filter. The file's **magic bytes** are
checked before anything is uploaded to object storage.
**Why.** The client-supplied `Content-Type` can't be trusted.

## ADR-014: Tests run against a real local Postgres
**Decision.** Integration tests use the Docker Postgres + PgBouncer stack by default, never a shared remote database.
**Why.** Real locking and transaction behaviour can't be faithfully mocked. Locally, the full suite ran in
~33 s versus 3+ minutes against a remote database, and nobody's shared data is put at risk.
