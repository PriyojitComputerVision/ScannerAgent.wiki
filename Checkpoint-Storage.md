# Checkpoint storage: PostgreSQL, SQLite or memory

Every scan is a LangGraph run, and every step of it is saved as a **checkpoint**. Checkpoints are what
let a scan **pause** for a person (sign-in, MFA code, source code, scope) and **resume**, and what let a
crashed or restarted server pick a scan up where it stopped. One setting decides where they are kept:
`CHECKPOINT_BACKEND`.

## The three stores

| Store | Kept after a restart | Shared by | Use it for |
| --- | --- | --- | --- |
| **PostgreSQL** | ✅ | every process and machine that uses the database | teams, several servers, hosted deployments |
| **SQLite** (default file `data/checkpoints/main.sqlite`) | ✅ | the processes on one machine | a single machine (the default) |
| **Memory** | ❌ | the scans of one process | tests, throwaway demos, read-only disks |

Every scan, whether it starts in the browser console, over WebSocket, from an MCP client or as an A2A
task, uses the store you choose. All three behave the same way:

- **Redaction:** passwords, tokens and sessions are kept out of every checkpoint.
- **Encryption at rest:** AES with `CHECKPOINT_ENCRYPTION_KEY`.
- **Retention:** scans older than `CHECKPOINT_RETENTION_HOURS` are deleted, together with their reports.

## How the store is chosen

```mermaid
flowchart LR
    A["CHECKPOINT_BACKEND=auto"] --> B{"CHECKPOINT_POSTGRES_URL set?"}
    B -- yes --> C{"Postgres reachable?"}
    C -- yes --> P["PostgreSQL"]
    C -- no --> S{"SQLite file usable?"}
    B -- no --> S
    S -- yes --> Q["SQLite"]
    S -- no --> M["Memory"]
```

| `CHECKPOINT_BACKEND` | Behaviour |
| --- | --- |
| `auto` (default) | Postgres when `CHECKPOINT_POSTGRES_URL` is set and reachable, else SQLite, else memory. Every fallback is logged with its reason. After Postgres could not be reached, `auto` uses the next store for **5 minutes** (no connect wait for every scan), then tries Postgres again. |
| `postgres` | Postgres only. Without a URL, or when it cannot be reached, the server does not start and MCP / A2A scans fail with the reason. |
| `sqlite` | The SQLite file only. If it cannot be opened, that is an error. |
| `memory` | Memory only: nothing is written to disk. |

An explicit choice never falls back. If you chose Postgres for durability, you never end up on memory
without noticing.

## Set up PostgreSQL

1. **Install the extra:** it adds LangGraph's `AsyncPostgresSaver` and the psycopg driver.
   ```bash
   pip install "pentest-agent[postgres]"      # in a repository checkout, uv sync already has it
   ```
2. **Create a database.** Any PostgreSQL works: your own server, Docker, or a hosted one such as Neon,
   Supabase, RDS or Cloud SQL. The tables (`checkpoints`, `checkpoint_blobs`, `checkpoint_writes`,
   `checkpoint_migrations`) are created on first use.
3. **Point ScopeGuard at it** in `.env`:
   ```
   CHECKPOINT_BACKEND=auto
   CHECKPOINT_POSTGRES_URL=postgresql://USER:PASSWORD@HOST:5432/DBNAME?sslmode=require
   CHECKPOINT_POSTGRES_POOL_SIZE=5
   ```
4. **Restart `pentest-agent`.** The log should say:
   ```
   Initializing asynchronous PostgreSQL checkpointer: postgresql://HOST/DBNAME
   ```

### Notes

- **The URL is a secret.** It is stored as a secret setting and never logged or shown; status lines show
  only host, port and database. Keep `.env` out of git: the repository's `.gitignore` already does.
- **Use TLS** for any database that is not on your own machine (`sslmode=require`).
- **Connection poolers work**, e.g. PgBouncer or Neon's `-pooler` host: the saver turns prepared
  statements off.
- **Hosted databases that sleep** (Neon, serverless tiers) take a few seconds to wake up. The 15-second
  connect timeout covers that.
- **Windows:** the Postgres driver needs a SelectorEventLoop. `pentest-agent` and `scopeguard-mcp`
  switch to one by themselves when Postgres is configured; with SQLite or memory nothing changes.

## What stays where it is

| Data | Where | Why |
| --- | --- | --- |
| A2A task list | memory (`InMemoryTaskStore`) | it never used SQLite; an A2A task's scan state is in the checkpoints |
| LLM daily-call counter (`LLM_CALLS_DB`) | local SQLite file | a per-machine cap shared with the MCP chatbot, a separate project without the Postgres driver |
| Reports, audit log, uploads | the working folder (`data/`) | files people download and verify, not checkpoints |

## Troubleshooting

| Log line | Meaning | Fix |
| --- | --- | --- |
| `Checkpoint store postgres not usable (cannot connect to the checkpoint database ...); trying sqlite` | `auto` fell back | Check the URL, the network and the database; it is retried after 5 minutes |
| `Postgres checkpoints need the postgres extra` | the driver is not installed | `pip install "pentest-agent[postgres]"` |
| `Postgres checkpoints need CHECKPOINT_POSTGRES_URL` | `CHECKPOINT_BACKEND=postgres` with no URL | Set the URL, or use `auto` |
| `Checkpoints are kept in memory only` | neither Postgres nor SQLite could be used | Fix the database, or the permissions of `data/checkpoints/` |
| `CHECKPOINT_ENCRYPTION_KEY is not set` | checkpoints are stored unencrypted | Set a long random key and keep it stable |

## Tests

`tests/test_checkpointer_backends.py` covers:

- the fallback order, and an explicit store failing instead of falling back;
- the database password never appearing in logs or errors;
- a pause and resume on the in-memory store, and retention on it;
- the Windows event-loop switch.

Its real-database test runs when `SCOPEGUARD_TEST_POSTGRES_URL` is set. CI's **postgres** job runs it on
every pull request against a throwaway PostgreSQL container.

Applies from **0.3.5** (PyPI `pentest-agent`; install the extra with `pip install "pentest-agent[postgres]"`).
