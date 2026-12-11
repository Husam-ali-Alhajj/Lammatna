# 2. Database Design

PostgreSQL 16 through Prisma ORM. **24 models**, **28 versioned migrations**. The diagram below shows the core
entities and relations with key fields only. Purchases, feedback and some Hive tables are left out for clarity.

## Entity-relationship diagram

```mermaid
erDiagram
    USER ||--o{ REFRESH_TOKEN : "has"
    USER ||--o| USER_TIMER_SETTINGS : "overrides"
    USER ||--o{ COIN_TRANSACTION : "ledger"
    USER ||--o{ ADMIN_AUDIT_LOG : "performs (admin)"
    USER ||--o{ MATCH : "creates"
    USER ||--o{ CHAMPIONSHIP : "creates"
    USER ||--o{ SEEN_QUESTION : "has seen"
    USER ||--o{ QUESTION_SUBMISSION_BATCH : "submits"

    CATEGORY ||--o{ QUESTION : "contains"
    CATEGORY ||--o{ FEUD_QUESTION : "contains"
    CATEGORY ||--o{ FOUR_PICS_QUESTION : "contains"
    CATEGORY ||--o{ QUESTION_SUBMISSION_BATCH : "target of"
    QUESTION ||--o{ SEEN_QUESTION : "seen as"

    QUESTION_SUBMISSION_BATCH ||--|{ QUESTION_SUBMISSION : "exactly 3"

    MATCH ||--|{ TEAM : "two teams"
    TEAM }o--o| AVATAR : "uses"
    CHAMPIONSHIP ||--o{ MATCH : "groups"
    CHAMPIONSHIP ||--|{ BRACKET_SLOT : "bracket"
    BRACKET_SLOT |o--o| MATCH : "played as"
    MATCH ||--o{ HIVE_MATCH_ACCESS : "access tokens"

    USER {
        uuid id PK
        string email UK
        string phone UK
        string passwordHash "argon2"
        enum role "USER | ADMIN"
        int coinBalance
    }
    REFRESH_TOKEN {
        uuid id PK
        string tokenHash "sha-256"
        datetime expiresAt
        datetime revokedAt
    }
    COIN_TRANSACTION {
        uuid id PK
        int amount
        int balanceAfter "snapshot"
        string reason
    }
    CATEGORY {
        uuid id PK
        string name
        enum type "NORMAL | FEUD | FOURPICS | HIVE"
        string imageUrl
    }
    QUESTION {
        uuid id PK
        int level "1..3"
        string prompt
        string answer
    }
    MATCH {
        uuid id PK
        string mode
        enum status "PENDING | IN_PROGRESS | COMPLETED | ABANDONED"
        json boardState "tiles, scores, streaks, timers"
    }
    TEAM {
        uuid id PK
        string name
        string color
    }
    BRACKET_SLOT {
        uuid id PK
        int round
        int slotIndex
        string winnerName
    }
    QUESTION_SUBMISSION {
        uuid id PK
        enum status "PENDING | APPROVED | REJECTED"
    }
```

## Model groups

| Group | Models | Notes |
|---|---|---|
| **Identity and auth** | User, PhoneVerification, RefreshToken | Only hashes are stored, never raw tokens or passwords |
| **Content** | Category, Question, FeudQuestion, FourPicsQuestion, HiveQuestion | Category `type` decides which question table applies |
| **Gameplay** | Match, Team, Avatar, HiveMatchAccess | Live match state sits in `Match.boardState` (JSON) |
| **Tournaments** | Championship, ChampionshipBracketSlot | Unique `(championship, round, slotIndex)` |
| **Economy** | CoinTransaction, AdminAuditLog, Purchase | Append-only ledger, and every admin action is audited |
| **Personalisation** | UserTimerSettings, SeenQuestion, SeenFeudQuestion, SeenFourPicsQuestion | Per-account preferences and question history |
| **Community** | QuestionSubmissionBatch, QuestionSubmission, Feedback | User-generated questions with admin review |

## Hybrid relational and JSON design

The most important modelling decision is **where the live game lives**:

- **Relational tables** hold anything we query, filter, join or need to keep consistent with constraints:
  users, questions, teams, brackets, ledger entries.
- **One JSON column (`Match.boardState`)** holds the live, quickly changing match state: the tile grid,
  per-tile mini-game state, scores, streaks, frozen timer settings and mode-specific data.

```jsonc
// simplified boardState
{
  "mode": "classical",
  "timerSettings": { "normalTurnSeconds": 30, "feudTurnSeconds": 20 },
  "scores":  { "<teamA>": 1240, "<teamB>": 980 },
  "streaks": { "<teamA>": 2 },
  "tiles": [
    { "id": "t1", "categoryId": "…", "level": 1, "tileType": "normal",
      "status": "claimed", "claimedBy": "<teamA>", "questionId": "…" },
    { "id": "t7", "tileType": "feud", "status": "open", "feudState": null }
  ]
}
```

**Why:** a match is always read and written as a whole and is never queried across matches. Keeping it in
one row means one row lock protects the whole game, and mini-game state can change shape without a migration.
The trade-off and the safeguards are covered in [Technical decisions](06-technical-decisions.md#adr-002-live-match-state-as-a-single-json-column).

## Migrations

- 28 Prisma migrations: `prisma migrate dev` while developing, `prisma migrate deploy` to apply them elsewhere.
- Migrations connect **directly** to Postgres (`DIRECT_URL`), because PgBouncer's transaction pooling doesn't support
  the session-level features that migrations need. Runtime traffic goes through the pooler (`DATABASE_URL`).
- Destructive changes are avoided where possible. Example: an old column that's no longer used was kept rather than dropped
  mid-sprint, and its removal was planned for later.
