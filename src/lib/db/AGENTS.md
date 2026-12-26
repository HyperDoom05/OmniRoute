# src/lib/db/ — SQLite Persistence Layer

**Purpose**: Domain-driven SQLite persistence. Each module owns a specific table set. Schema migrations are versioned and idempotent. No raw SQL in routes — all ops go through `src/lib/db/` modules.

Live count: `ls src/lib/db/*.ts | wc -l` (currently 158). Migrations: `ls src/lib/db/migrations/*.sql | wc -l` (currently 220).

---

## Core Infrastructure

- **`core.ts`** — `getDbInstance()` returns singleton `better-sqlite3` with WAL journaling. Re-exports `rowToCamel()` (snake_case → camelCase) from `caseMapping.ts`; `encryptConnectionFields()`, for provider credentials at rest, is in `encryption.ts`. `SCHEMA_SQL` defines **19 base tables** (verify: `grep -c "CREATE TABLE" src/lib/db/core.ts` minus 1 for `_omniroute_migrations`). Native-load / missing-driver classification lives in `sqliteLoadError.ts` and is re-exported from here.
- **`migrationRunner.ts`** — Applies versioned SQL files from `db/migrations/` inside transactions. Tracks applied migrations in `_omniroute_migrations`. Each migration is idempotent.
- **`db/migrations/`** — 220 SQL files (`001_initial_schema.sql` → `223_call_logs_queue_wait_ms.sql`; numbering has intentional gaps). Each runs in a transaction, never fails partially.
- The old `localDb.ts` barrel has been removed — consumers must import from the owning named module below.

## Key Domain Modules

| Module                 | Tables / Scope           | Responsibility                                      |
| ---------------------- | ------------------------ | --------------------------------------------------- |
| `providers.ts`         | `provider_connections`   | OAuth/API key provider registration and credentials |
| `models.ts`            | `key_value`              | Model definitions, capabilities, pricing            |
| `combos.ts`            | `combos`                 | Combo routing configs, target ordering              |
| `apiKeys.ts`           | `api_keys`               | API key lifecycle, scopes, quota tracking           |
| `settings.ts`          | `key_value` (`settings`) | KV store for system configuration                   |
| `secrets.ts`           | `key_value` (`secrets`)  | Encrypted secret storage (API keys at rest)         |
| `quotaSnapshots.ts`    | `quota_snapshots`        | Historical quota usage for analytics                |
| `quotaPools.ts`        | `quota_pools`            | Quota-Share pool management                         |
| `creditBalance.ts`     | `key_value`              | Per-provider credit tracking                        |
| `compression.ts`       | compression settings     | Prompt compression pipeline config                  |
| `compressionCombos.ts` | `compression_combos`     | Per-combo compression pipeline assignments          |
| `evals.ts`             | eval tables              | Eval framework persistence                          |
| `webhooks.ts`          | `webhooks`               | Event-driven webhook subscriptions and logs         |
| `reasoningCache.ts`    | reasoning cache          | Hybrid in-memory + SQLite reasoning replay          |
| `skills.ts`            | `skills`                 | Skill registration and metadata                     |
| `plugins.ts`           | `plugins`                | Plugin marketplace state                            |
| `gamification.ts`      | gamification tables      | Levels, badges, leaderboard                         |
| `notion.ts`            | notion tables            | Notion integration state                            |
| `obsidian.ts`          | obsidian tables          | Obsidian vault integration state                    |
| `files.ts`             | file storage             | Uploaded file management                            |
| `batches.ts`           | batch processing         | Batch job tracking                                  |
| `featureFlags.ts`      | feature flags            | Runtime feature flag overrides                      |
| `backup.ts`            | backup ops               | Serialize/deserialize entire DB state               |
| `cleanup.ts`           | cleanup ops              | Stale data purging                                  |
| `healthCheck.ts`       | health ops               | DB health monitoring                                |
| `databaseSettings.ts`  | database settings        | DB-level configuration                              |

Full list: `ls src/lib/db/*.ts | wc -l` (158 files). Drift detection: `npm run check:docs-counts`.

## Encryption & Security

- **Sensitive fields** (API keys, OAuth tokens, connection strings) encrypted at rest using AES-256-GCM
- **`encryptConnectionFields()`** in `encryption.ts` — automatic encryption when storing provider credentials
- **`secrets.ts`** — dedicated encrypted store for long-term secret handling
- **Never log** SQLite encryption keys or raw secrets; always use redacted values in logs

## Adding a New Domain Module

1. Create `src/lib/db/[module].ts` with CRUD functions
2. If new tables: create migration with `npm run db:new-migration -- <description>` (writes `db/migrations/YYYYMMDDHHMMSS_<description>.sql`, UTC; see `docs/ops/DATABASE_GUIDE.md`)
3. Migration runs automatically at startup via `migrationRunner.ts`
4. Add unit tests in `tests/unit/db/`

## Anti-Patterns

- Raw SQL in routes — always use domain module functions
- Direct `prepare()` statements outside `db/` — breaks modularity
- Recreating the removed `localDb.ts` barrel — import specific modules instead
- Skipping migrations for schema changes — all changes go through `db/migrations/`
