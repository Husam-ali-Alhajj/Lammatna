# 7. Testing and Code Quality

## Test suite

| | |
|---|---|
| Framework | Jest 30 + ts-jest |
| Test files | 21 (placed next to the code they test, `*.test.ts`) |
| Test cases | ~160 |
| Database | Real PostgreSQL + PgBouncer in Docker; never a shared remote database by default |

### What's covered

| Area | Examples |
|---|---|
| **Scoring rules** | Speed-bonus curve, streak bonus, steal percentage, burned tiles |
| **Mini-games** | Feud rank points (300→60), 4-Pics picture points (800→200), opponent-guess handoff |
| **Board generation** | Category and level validation, Randomiser draw rules, preferring unseen questions |
| **Match completion** | Winner and tie detection, bracket advance in the same transaction |
| **Concurrency** | Parallel buzzes with `Promise.allSettled`, where exactly one wins the row lock |
| **Hive** | Grid generation, token hashing and session access, BFS win detection, phase changes |
| **Routes** | Status codes, authorization guards, validation errors |
| **Community** | Submission batch rules, review gating, once-only coin grants |

### Unit vs integration

- **Unit**: pure functions such as scoring, tile resolution, grid and win detection, and the state transitions in the board-state JSON.
- **Integration**: services and routes that run real transactions and row locks. These run against the local
  Docker database, because locking behaviour can't be faithfully mocked.

## Review-driven coding rules

After a full security and code review partway through the project, every bug it found became a written
**coding rule**, recorded with the place it was first found. Each new piece of work is checked against these rules:

| Rule | Why it exists |
|---|---|
| Inside a row lock, use the transaction client for **every** query | The global client silently bypasses the lock |
| Only one `PrismaClient` instance | A second instance doubles the connection pool behind PgBouncer |
| The error handler is mounted last, and no router is mounted twice | Otherwise errors skip the handler and middleware runs twice |
| Check that route → service arguments line up | TypeScript can't catch two `string` arguments swapped by position |
| Never log secrets, OTPs, tokens or personal data | Logs get shipped to other systems |
| Authentication ≠ authorization | Every resource route also needs an ownership or role check |
| Test constants must match production constants | A test asserting the wrong points table gave false confidence, so it was fixed |
| Check uploads by magic bytes | The client's `Content-Type` can't be trusted |
| Say why any public endpoint is public | Public routes were reviewed, and one was locked down because it exposed storage URLs |

## Tooling

- **TypeScript** in strict mode, ESLint (`@typescript-eslint`), Prettier
- **Sprint workflow**: numbered tasks per track and sprint, a shared decision log (ADRs), and a rules file
  every contributor follows
