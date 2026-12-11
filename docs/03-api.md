# 3. API Reference

A JSON REST API with about **75 endpoints** across 12 route modules, plus a Socket.IO channel for real-time
updates. This page documents the **endpoint groups and representative endpoints**. It's a summary,
not the full internal contract.

## Conventions

| Topic | Convention |
|---|---|
| Base path | `/api` |
| Auth | `Authorization: Bearer <accessToken>` (15-minute JWT); refresh via httpOnly cookie |
| Body | `application/json`; image uploads use `multipart/form-data` |
| Errors | `{ "error": "MACHINE_READABLE_CODE" }` with `400 / 401 / 403 / 404 / 409 / 429 / 500` |
| Admin routes | Under an `/admin/` segment, guarded by `requireAdmin` |
| Match routes | Guarded by `requireMatchCreator`: only the match's creator can drive it |

**Legend:** 🌐 public · 🍪 refresh cookie · 🔑 logged in · 👑 admin · 🎮 match creator · 📱 Hive session cookie

## Endpoint groups

| Module | # | Purpose |
|---|---|---|
| Auth | 5 | Register (two-step), login, refresh, logout |
| Content: categories and normal questions | 11 | Question library management |
| Content: Feud questions | 5 | Ranked-answer survey questions |
| Content: 4-Pics questions | 5 | Four-image guessing questions |
| Matches | 12 | Create a match, select and resolve tiles, mini-game actions, results |
| Hive | ~15 | Real-time buzzer mode: join, buzz, judge, letters, timeouts |
| Championships | 3 | Create a tournament, view the bracket, start a bracket match |
| Wallet | 4 | Coin balance, history, admin adjustments, audit log |
| Question submissions | 7 | Submit questions, admin review, coin grants |
| Avatars | 5 | Team avatars (admin upload / manage) |
| Settings | 2 | Per-user game timer preferences |
| Health | 1 | Liveness check |

## Representative endpoints

### Auth
| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register/start` | 🌐 | Email + phone + password → sends an SMS code, returns a short-lived registration token |
| POST | `/api/auth/register/verify` | 🌐 | Registration token + code → creates the account and logs in |
| POST | `/api/auth/login` | 🌐 | Returns an access token and sets the refresh cookie |
| POST | `/api/auth/refresh` | 🍪 | Rotates the refresh token and returns a new access token |
| POST | `/api/auth/logout` | 🍪 | Revokes the refresh token and clears the cookie |

### Matches
| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/api/matches` | 🔑 | Create a match: mode, categories, team names, avatars |
| POST | `/api/matches/:id/tiles/:tileId/normal/select` | 🎮 | Start a normal question; the server stamps the start time and deadline |
| POST | `/api/matches/:id/resolve` | 🎮 | Referee verdict: `teamA_correct`, `teamB_correct`, `both_wrong` |
| POST | `/api/matches/:id/tiles/:tileId/feud/select` | 🎮 | Open a Feud mini-game on a tile |
| POST | `/api/matches/:id/tiles/:tileId/fourpics/pause` | 🎮 | A team buzzes in during 4-Pics |
| POST | `/api/matches/:id/randomiser/draw` | 🎮 | Draw the next random question (Randomiser mode) |
| GET  | `/api/matches/:id/results` | 🎮 | Final scores and winner |

### Content (question library)
| Method | Path | Access | Description |
|---|---|---|---|
| GET  | `/api/categories/available` | 🔑 | Categories that can be picked for a match (no questions) |
| POST | `/api/categories` | 👑 | Create a category |
| POST | `/api/categories/:id/photo` | 👑 | Upload a category image (checked by magic bytes, stored in R2) |
| GET  | `/api/categories/:id/questions` | 👑 | Read the question library |

### Wallet and community
| Method | Path | Access | Description |
|---|---|---|---|
| GET  | `/api/wallet/balance` | 🔑 | Current coin balance |
| GET  | `/api/wallet/transactions` | 🔑 | Ledger history |
| POST | `/api/wallet/admin/adjust` | 👑 | Credit or debit coins; the balance can't go negative; audited |
| POST | `/api/question-submissions` | 🔑 | Submit a batch of exactly 3 questions |
| POST | `/api/admin/question-submissions/:batchId/questions/:questionId/approve` | 👑 | Publish a submitted question |
| POST | `/api/admin/question-submissions/:batchId/grant-coins` | 👑 | One-time coin reward per batch, once every question is reviewed |

### Hive (real-time)
| Method | Path | Access | Description |
|---|---|---|---|
| POST | `/api/hive/matches` | 🔑 | Create a Hive match; issues single-use referee and buzzer join links |
| POST | `/api/hive/matches/:id/join` | 🌐 | Exchange a join token for a role-scoped session cookie |
| POST | `/api/hive/matches/:id/buzz` | 📱 | Buzz in. The row lock decides who wins a race |
| POST | `/api/hive/matches/:id/judge` | 📱 | The referee marks the answer correct or wrong |
| GET  | `/api/hive/matches/:id/snapshot` | 📱 | Full state for reconnecting clients |

## Example

```http
POST /api/matches/9f1c…/resolve
Authorization: Bearer eyJhbGciOi…
Content-Type: application/json

{ "tileId": "t12", "outcome": "teamA_correct" }
```

```json
200 OK
{
  "tile":   { "id": "t12", "status": "claimed", "claimedBy": "teamA" },
  "scores": { "teamA": 1340, "teamB": 980 },
  "pointsAwarded": 260,
  "matchStatus": "IN_PROGRESS"
}
```

```json
409 Conflict
{ "error": "TILE_NOT_OPEN" }
```

*(The payloads are illustrative and the shapes are simplified.)*

## Real-time channel

The real-time channel uses Socket.IO. **All state changes go through REST**, and the socket only *broadcasts* the
resulting state to everyone in the match room. That keeps a single code path for validation and locking.
See [ADR-005](06-technical-decisions.md#adr-005-rest-for-changes-socketio-for-broadcasts).
