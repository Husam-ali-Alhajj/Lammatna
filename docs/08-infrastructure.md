# 8. Infrastructure and Local Setup

## Local stack (Docker Compose)

```mermaid
flowchart LR
    subgraph Docker["docker compose"]
        APP["app<br/>Node 22 · tsx watch<br/>:3000"]
        PGB["pgbouncer<br/>transaction pooling<br/>127.0.0.1:6432"]
        DB[("postgres:16-alpine<br/>127.0.0.1:5432<br/>volume: db_data")]
        APP -- "DATABASE_URL" --> PGB --> DB
    end
    DEV["Developer machine<br/>prisma migrate"] -- "DIRECT_URL" --> DB
    JEST["Jest"] -- "local defaults" --> PGB
    APP -- "S3 API" --> R2[("Cloudflare R2")]
```

| Service | Image | Notes |
|---|---|---|
| `db` | `postgres:16-alpine` | Health check with `pg_isready`; data kept in a named volume |
| `pgbouncer` | `edoburu/pgbouncer` | `POOL_MODE=transaction`, SCRAM-SHA-256 auth, starts once the DB is healthy |
| `app` | Node 22 alpine | Hot reload (`tsx watch`); reaches the database through Docker's internal DNS |

**Security details**
- Postgres and PgBouncer are bound to **`127.0.0.1` only**, so they can't be reached from the local network.
- Required variables use the `${VAR:?message}` syntax, so Compose **won't start** with missing credentials.
- Secrets live in `.env` files that git ignores. A committed `.env.example` documents the variable names.

## Connection strategy

| URL | Path | Used by |
|---|---|---|
| `DATABASE_URL` | App → PgBouncer → Postgres | All runtime queries (pooled) |
| `DIRECT_URL` | Direct → Postgres | Prisma migrations only |

## Test-database isolation

The test setup **defaults to the local Docker database**. It sets local connection strings before
loading `.env`, and `.env` never overwrites a variable that's already set. Running the tests can't touch a shared
or remote database by accident; pointing them somewhere else takes an explicit override.

## Object storage

Category images and avatars go to **Cloudflare R2** through the AWS S3 SDK v3. Each upload passes through:

1. Multer size limit and MIME filter (first gate)
2. A **magic-byte** check with `file-type`
3. Upload to R2; only the public URL is stored in Postgres

## Environment configuration

The app reads its database URLs, token-signing secrets, storage credentials and the allowed frontend origin
(for CORS) from environment variables. Nothing sensitive is hard-coded.

## Running it (in the original repo)

```bash
docker compose up -d db pgbouncer   # database + pooler
cd backend
npm install
npx prisma migrate deploy           # apply 28 migrations
npm run dev                         # API on :3000
npm test                            # Jest against the local database
```
