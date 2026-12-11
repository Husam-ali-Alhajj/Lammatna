# 5. Game Engine and Concurrency

## The core problem

Two teams (and a referee) act on the same match at nearly the same time, and every action is a
**read-modify-write** of one JSON document. Without coordination, two requests can read the same state and the
second write silently overwrites the first. That means lost points, a tile claimed twice, or a match that never ends.

## Solution: a row lock per match

```ts
// simplified
export async function withMatchLock<T>(matchId: string, fn: (tx: TransactionClient) => Promise<T>) {
  return prisma.$transaction(async (tx) => {
    await tx.$queryRaw`SELECT id FROM matches WHERE id = ${matchId} FOR UPDATE`;
    return fn(tx);              // every read and write below uses tx, never the global client
  });
}
```

- `FOR UPDATE` makes concurrent requests for the **same match** wait their turn, while different matches never block each other.
- Each action also checks the **current phase** (for example "tile is open", "awaiting answer"). Once the first
  request moves the phase forward, the requests queued behind it fail cleanly. This gives
  idempotency without separate idempotency keys.
- This was verified with a concurrent test: `Promise.allSettled([buzz(teamA), buzz(teamB)])` → exactly one succeeds.

```mermaid
sequenceDiagram
    participant A as Team A buzz
    participant B as Team B buzz
    participant DB as Postgres row lock
    A->>DB: SELECT … FOR UPDATE (acquired)
    B->>DB: SELECT … FOR UPDATE (waits)
    A->>DB: phase=open ✓ → phase=awaitingJudge, COMMIT
    DB-->>B: lock acquired
    B->>DB: phase=awaitingJudge ✗ → reject
```

### Atomic match completion

After **every** tile change, `finalizeBoardStateUpdate()` runs inside the same transaction:

1. Are all tiles resolved (claimed or burned)?
2. If so: compute the winner or a tie, set the match to `COMPLETED`.
3. If the match belongs to a championship: write the winner into the bracket slot and move them to the
   next round's slot.
4. Commit, so either all of this happens or none of it does.

## Game modes

| Mode | Board | Key rule |
|---|---|---|
| **Classical** | Category columns × 3 difficulty levels (2 questions per level) | Jeopardy-style free choice |
| **Ladder** | Same layout as Classical | Levels unlock in order; level N+1 opens when level N is cleared |
| **Randomiser** | No pre-built board | Questions are drawn one at a time during play from the selected categories |
| **Hive** | 5×5 letter grid | Real-time buzzer; first team to connect its two opposite edges wins |

**Tile types** inside a board: normal questions, **Feud** (survey-style ranked answers) and **4-Pics** (guess
the word from four pictures revealed one by one).

### Two-phase tile setup
Feud and 4-Pics tiles are created with empty state when the board is generated. Their full state is built
**when a team selects the tile**. That keeps match creation fast and the board small.

## Scoring

| Situation | Points |
|---|---|
| Correct answer | Base points for the level **+ speed bonus** (falls linearly to 0 by half-time) **+ streak bonus** (3+ in a row) |
| Steal (other team answers after a miss) | A percentage of base points, no bonuses |
| Both wrong | Tile burns, nobody scores |
| Feud | 300 / 240 / 180 / 120 / 60 by answer rank |
| 4-Pics | 800 / 600 / 400 / 200 depending on which picture the answer came at; the last picture becomes a 200-point guess for the opponent |

## Server-side timers

Clients **don't report how long an answer took**. When a timer starts, the server writes `startedAt` and
`deadline` into the board state, and every later action is checked against the server clock, with a 2-second
tolerance for network delay.

- Late answers count as wrong.
- Early "timeout" calls are rejected (`*_WINDOW_NOT_EXPIRED`).
- The speed bonus comes from server timestamps, so faking the elapsed time no longer
  earns extra points. (Before this change, a client could send a negative elapsed time.)
- The creator's timer preferences are **frozen into the match** when it's created, so changing settings never affects a
  game that's already running.

## Hive win detection

The win check is a **multi-source breadth-first search**. It starts from every tile the team owns on its
starting edge, walks through neighbouring tiles of the same colour, and stops as soon as it reaches the target edge.
The path is rebuilt from a parent map, so the UI can highlight the winning chain.
It's O(tiles) per check, which is trivial on a 25-tile grid.

## Fresh questions per account

Board generation **prefers questions the account hasn't seen** in that category. When the pool runs out, it reuses the
questions seen longest ago and adds a warning to the create-match response. It never silently repeats a
question and never blocks a match.
