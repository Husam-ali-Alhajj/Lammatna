# Lammatna: Trivia Game Backend (Case Study)

> **This is a documentation-only case study.** The source code lives in a private, team-owned repository
> and isn't published here. This repo explains how the system is designed and built, and my part in it.

**Lammatna** is the backend for a live, team-vs-team trivia board game. A host runs the match on a screen
and two teams take turns picking tiles from a grid of categories. They answer questions, play
mini-games, and claim tiles as territory. The backend handles the game rules, scoring, timers, tournaments,
user accounts, an in-app coin wallet, and a review flow for questions that users submit.

```mermaid
flowchart LR
    Host["Host / referee UI"] -->|REST + JWT| API
    Phones["Player phones (Hive mode)"] -->|REST + session cookie| API
    API["Express + TypeScript API"] -->|Socket.IO broadcasts| Phones
    API -->|Prisma| PGB["PgBouncer<br/>(transaction pooling)"]
    PGB --> PG[("PostgreSQL 16")]
    API -->|S3 API| R2[("Cloudflare R2<br/>images")]
```

## At a glance

| | |
|---|---|
| **Type** | REST API + real-time (Socket.IO), backend only |
| **Stack** | TypeScript, Node 22, Express 4, Prisma 6, PostgreSQL 16, PgBouncer, Socket.IO 4, Cloudflare R2, Docker |
| **Size** | ~10.8k lines of TypeScript across 93 files, 24 database models, 28 migrations |
| **API** | ~75 endpoints in 12 route modules + a WebSocket channel |
| **Game modes** | Classical, Randomiser, Ladder, Hive (real-time buzzer) + championship brackets |
| **Tests** | Jest + ts-jest, 21 test files, ~160 test cases, run against a real Postgres |
| **Team** | 4 contributors, sprint-based workflow (Jul – Oct 2026) |

## My role

Team project. I'm the main contributor: **44 of 56 commits on `main`**. My main areas:

- **Authentication**: two-step phone-verified sign-up, JWT access tokens, refresh-token rotation, rate limiting
- **Data model**: most schema design and migrations (Prisma / PostgreSQL)
- **Match engine and board generation** (co-authored): row-locked board-state updates, match completion,
  Classical / Ladder board generators
- **Coin wallet**: transaction ledger with balance snapshots, plus an admin audit log
- **Question submissions**: users submit questions, admins review them and grant coins
- **Seen-question tracking**: each account gets questions it hasn't seen before
- **Avatars and file uploads**: validated by file signature (magic bytes), stored in Cloudflare R2
- **Local infrastructure**: Docker Compose with Postgres + PgBouncer, and test-database isolation

Teammates led the Hive real-time mode, the Socket.IO layer, user timer settings and the championship mode adapters.

## Documentation

| # | Document | What's inside |
|---|---|---|
| 1 | [System architecture](docs/01-architecture.md) | Component diagram, layering, request lifecycle |
| 2 | [Database design (ERD)](docs/02-database.md) | Entity-relationship diagram, model groups, JSON board state |
| 3 | [API reference](docs/03-api.md) | Endpoint groups, conventions, examples, error format |
| 4 | [Authentication and authorization](docs/04-authentication.md) | Sign-up, login and refresh flows, middleware chain, rate limits |
| 5 | [Game engine and concurrency](docs/05-game-engine.md) | Row locking, game modes, scoring, server-side timers |
| 6 | [Technical decisions](docs/06-technical-decisions.md) | ADR-style log of the key design choices and trade-offs |
| 7 | [Testing and code quality](docs/07-testing-and-quality.md) | Test strategy, review-driven coding rules |
| 8 | [Infrastructure and local setup](docs/08-infrastructure.md) | Docker Compose, connection pooling, storage, environments |

## Highlights

- **Race-free game state.** Every tile change runs inside a Postgres `SELECT … FOR UPDATE` row lock, so
  two teams buzzing at the same moment can't corrupt a match.
- **Atomic match completion.** Finishing a match, picking the winner and advancing the tournament bracket
  happen in a single transaction.
- **The server owns the clock.** Game timers are stamped server-side, so a client can't fake its answer
  time to earn a bigger speed bonus.
- **Pluggable tournament modes.** A new game mode can join championships by adding one adapter file,
  without touching any shared code.
- **Security by default.** Argon2 password hashing, hashed and rotated refresh tokens, httpOnly
  `SameSite=Strict` cookies, rate limits on every auth route, uploads validated by magic bytes, Helmet headers.
