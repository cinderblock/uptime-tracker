# Architecture

## Library vs. standalone entry

`src/index.ts` exports `createWorker({ config, ddnsClients, connect })` and never imports `./config`. Only `src/worker.ts` imports `./config`, for deploying this repository directly.

This separation lets another repository vendor `uptime-tracker` (as a git submodule, subtree, or path dependency) and point its own `wrangler.toml` at a 3-line entry file without placing untracked files inside the vendored tree.

Configuration is a TypeScript module rather than a Workers `[vars]` JSON blob because `[vars]` values are limited to 5 KB and parsing JSON on every cold start eats into the Free plan's 10 ms CPU ceiling.

## Source layout

| File                     | Purpose                                                                     |
| ------------------------ | --------------------------------------------------------------------------- |
| `src/worker.ts`          | Standalone Worker entry; the only file that imports `src/config.ts`.        |
| `src/index.ts`           | Library entry (`createWorker`), HTTP routing, cron handler, alert dispatch. |
| `src/types.ts`           | Shared config, check result, timeline, notification, and `Env` types.       |
| `src/plan.ts`            | Free/paid plan profiles, env overrides, tick cadence, chart gap intervals.  |
| `src/checks.ts`          | HTTP/HTTPS/`www` checks, retry-on-glitch, concurrency pool, check budget.   |
| `src/secret-services.ts` | Validates `SECRET_SERVICES`, injects services, scrubs secrets from errors.  |
| `src/socket-probe.ts`    | Direct plain-HTTP and TCP probes over `cloudflare:sockets`.                 |
| `src/storage.ts`         | D1/KV access, history, transitions, DDNS queries; dispatches by plan.       |
| `src/rollups.ts`         | Paid-plan KV chart tiers and uptime counters with hourly cold fold.         |
| `src/storage-free.ts`    | Free-plan D1 `blobs` and `uptime_hourly` rollups.                           |
| `src/check-tables.ts`    | Raw `checks` / `checks_legacy` union, id-based binary search, retention.    |
| `src/read-memo.ts`       | Per-isolate read memoization keyed by generation timestamp.                 |
| `src/auth.ts`            | HMAC session cookies, public allowlist, D1 login throttling, usage bearer.  |
| `src/rate-limit.ts`      | Optional per-IP `RATE_LIMITER` middleware for non-admins.                   |
| `src/subscribers.ts`     | Per-device notification settings storage and pure dispatch planner.         |
| `src/push.ts`            | Zero-dependency Web Push (RFC 8291 `aes128gcm` + RFC 8292 VAPID).           |
| `src/ui.ts`              | Server-rendered dashboard HTML, CSS, and client polling/chart JS.           |
| `src/icons.ts`           | Embedded PNG PWA icons.                                                     |
| `src/base64.ts`          | Base64url encode/decode helpers.                                            |
| `src/cost/`              | Cloudflare GraphQL poller, pricing tables, `/api/usage`, thresholds, panel. |

## Cron tick lifecycle

Each scheduled invocation runs:

1. **Resolve config & plan**: merges `SECRET_SERVICES` into static config (cached per secret value per isolate) and resolves the active `PlanProfile`.
2. **Load prior state**: fetches last-checked timestamps, prior status (for merge + retry decisions), and subscriber dispatch view in parallel.
3. **Run budgeted checks** (`runBudgetedChecks`):
   - Orders services with at least one enabled push subscriber first, then remaining services; within each group, sorts by oldest `lastCheckedTime` plus up to 60 s random jitter.
   - Ramps concurrency according to `CHECK_CONCURRENCY` and stops before exceeding `CHECK_BUDGET` (or on a runtime subrequest limit).
   - Retries a failed check once immediately if the previous result for that URL was `'up'`, collapsing both round-trips into one result so transient glitches show as a latency spike instead of false downtime.
4. **Persist results**: merges fresh results over cached status for unchecked services, batch-inserts raw results into D1 `checks`, updates rollups (`recordRollups`), and saves the hot status blob (`saveCurrentStatus`) — strictly in that order so the status blob's `lastUpdate` only advances after rollups are written.
5. **Background work (`ctx.waitUntil`)**:
   - Refreshes the paid-plan KV DDNS cache.
   - Dispatches Web Push notifications (service outages/recoveries, DDNS staleness/IP changes, GitHub workflow failures/recoveries) sharing one per-tick `pushBudget`.
   - Updates the sparse transition timeline (`recordTransitions`) across services, GitHub workflows, and DDNS clients (90-day retention, capped at 1,000 flips per lane; written only when state changes).
   - On configured cadences: polls Cloudflare GraphQL Analytics, evaluates cost thresholds, and cleans up expired rows (`checks`, `uptime_hourly`, `ddns_log`, `notification_log`, `usage_log`, `login_attempts`).

## Storage and D1 cost design

### Low-write `checks` table

D1 counts every index update and `AUTOINCREMENT` sequence update as a row written. [`migrations/0013_checks_cheaper_table.sql`](../migrations/0013_checks_cheaper_table.sql) replaces the original multi-index table with:

- Plain `INTEGER PRIMARY KEY` (no `sqlite_sequence` write).
- `idx_checks_svc_ts ON checks(service, timestamp DESC)` for per-service history and per-service `/errors`.
- Partial index `idx_checks_down_ts ON checks(timestamp DESC) WHERE status = 'down'` for `/errors`.

Passing checks write **2 D1 rows** (the row plus one index entry); failing checks write 3. Time-bounded reads without a general timestamp index (retention cleanup, free-plan 6-hour chart tail, rollup rebuilds) locate the starting `id` via a recursive SQL binary search over the primary key ([`src/check-tables.ts`](../src/check-tables.ts)).

Migration `0013` renames the previous table to `checks_legacy` instead of copying it, avoiding a large one-time write spike. Readers `UNION ALL` both tables until retention sweeps empty `checks_legacy`.

### Read memoization

[`src/read-memo.ts`](../src/read-memo.ts) caches expensive chart and uptime reads in memory inside each warm Worker isolate, keyed by the status blob's `lastUpdate` timestamp (and on Paid, cold rollup blobs keyed by `coldGen`). Repeat dashboard loads between cron ticks cost a single status read instead of re-scanning `uptime_hourly` or re-parsing cold KV blobs.

The transition timeline is written _after_ the status blob, so it is not memoized by `lastUpdate` (it is a single small read).

## HTTP request flow

1. Resolve effective config and plan; on `localhost`, trigger a background refresh if cached status is older than 60 seconds.
2. Validate auth configuration (`DASHBOARD_PASSWORD` requires `AUTH_SECRET`).
3. Check admin cookie; apply `RATE_LIMITER` to non-admins (except PWA assets, `/health`, and `/api/usage`).
4. Enforce route access:
   - Always public: PWA static assets, `/health`, `/login`, `/logout`, and `/api/usage` (uses its own `USAGE_TOKEN` bearer header).
   - Public-mode allowlist (`PUBLIC_DASHBOARD = "true"`): `/`, `/api/poll`, `GET /api/history`, `/api/subscribe`, `/api/unsubscribe`, `/api/notification-settings`.
   - Admin-only: `/errors`, `/api/errors`, `/ddns`, `/api/ddns-log`, `/subscriptions`, `/api/subscriptions`, `/api/cost`, `DELETE /api/history`, `POST /api/probe`.
5. `GET /` streams the dashboard HTML immediately with status and uptime, then appends inline `<script>` tags once chart and timeline queries finish. Clients poll `/api/poll` for lightweight status updates and `/api/poll?full` at the slower interval to refresh charts and uptime.
