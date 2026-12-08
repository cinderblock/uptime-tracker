# Cloudflare Plans (Free vs. Paid)

`uptime-tracker` supports both Cloudflare Workers Free ($0/mo) and Workers Paid ($5/mo), controlled by `PLAN` in `wrangler.toml`.

## Why the two profiles differ

Cloudflare's free and paid tiers have inverted bottlenecks:

| Limit                      | Workers Free ($0/mo)     | Workers Paid ($5/mo)         |
| -------------------------- | ------------------------ | ---------------------------- |
| CPU per invocation         | **10 ms** (not raisable) | 30 s (configurable to 5 min) |
| Subrequests per invocation | **50**                   | 10,000                       |
| Outgoing connections       | 6 simultaneous           | 6+ (ramped by config)        |
| KV writes                  | **1,000/day**            | 1M/month                     |
| D1 rows written            | 100,000/day              | 50M/month                    |
| D1 rows read               | 5M/day                   | billed per row scanned       |

- On **Free**, KV writes (1,000/day) and CPU time (10 ms/invocation) are tight, while D1 has ample daily read/write headroom. Storing and rewriting large KV JSON blobs every tick would exceed both limits.
- On **Paid**, KV writes are plentiful and D1 bills per row scanned, so precomputed KV blobs keep dashboard reads off D1 entirely.

Because of this, `PLAN` selects both a bundle of budgets and the aggregate storage backend (`aggregateStore` in [`src/plan.ts`](../src/plan.ts)).

## Profile defaults

`PLAN` defaults to `"paid"` when unset. Keep `[triggers] crons` and `CRON_INTERVAL_MINUTES` in sync:

```toml
# Free plan example
[triggers]
crons = ["*/5 * * * *"]

[vars]
PLAN = "free"
CRON_INTERVAL_MINUTES = "5"
CHECK_CONCURRENCY = "6"
```

| Setting                       | `PLAN = "free"`               | `PLAN = "paid"` (default)     | Env override             |
| ----------------------------- | ----------------------------- | ----------------------------- | ------------------------ |
| Recommended cron              | `*/5 * * * *` (5 min)         | `* * * * *` (1 min)           | `CRON_INTERVAL_MINUTES`  |
| Check budget per tick         | `30` subrequests              | `500` subrequests             | `CHECK_BUDGET`           |
| Concurrency default           | `"6"`                         | `"25"`                        | `CHECK_CONCURRENCY`      |
| Push budget per tick          | `10` deliveries               | `500` deliveries              | —                        |
| Aggregate store               | D1 (`blobs`, `uptime_hourly`) | KV (precomputed blobs)        | —                        |
| Routine KV writes             | none (cost monitor only)      | every tick + hourly cold fold | —                        |
| Raw check history retention   | `7` days                      | `30` days                     | `HISTORY_RETENTION_DAYS` |
| Cleanup cadence               | every 12 ticks (60 min)       | every 5 ticks (5 min)         | —                        |
| Cost threshold check cadence  | every 12 ticks (60 min)       | every tick (1 min)            | —                        |
| Cost analytics poll cadence   | every 12 ticks (60 min)       | every 60 ticks (60 min)       | —                        |
| Dashboard poll (light / full) | 60 s / 10 min                 | 30 s / 5 min                  | —                        |

## How aggregates work on each plan

### Free (`aggregateStore: "d1"`)

Implemented in [`src/storage-free.ts`](../src/storage-free.ts) (tables from [`migrations/0009_free_plan_rollups.sql`](../migrations/0009_free_plan_rollups.sql)):

- Current status (`cache:hot`) and the transition timeline (`cache:transitions`) live as single JSON rows in the D1 `blobs` table.
- Each cron tick upserts per-service, per-hour counters into `uptime_hourly` (one statement per service checked).
- Dashboard reads compute 24h/7d/30d uptime from `uptime_hourly` and assemble charts from `uptime_hourly` (older than 6 hours) plus 1-minute decimated rows from `checks` (last 6 hours). In-isolate read memoization ([`src/read-memo.ts`](../src/read-memo.ts)) avoids re-running those scans until the next cron tick.

**Chart and uptime trade-offs on free:**

- Older than 6 hours, chart points come from `uptime_hourly`, which aggregates all checks for a service by hour (plotting `lat_max` and marking the hour down if _any_ check failed).
- With default 7-day retention, the 30-day uptime column reflects the 7 days retained.

### Paid (`aggregateStore: "kv"`)

Implemented in [`src/rollups.ts`](../src/rollups.ts) and [`src/storage.ts`](../src/storage.ts):

- Current status (`cache:hot`), DDNS cache (`cache:ddns`), transition timeline (`cache:transitions`), and chart/uptime rollups all live in KV so dashboard page loads do not query D1.
- Chart and uptime rollups are split into **cold** blobs (`cache:chart-tiered`, `cache:uptime-buckets`, rewritten once per hour) and a small **recent** blob (`cache:rollups-recent`, updated each tick).
- Charts decimate each service's primary check (`https` or `secret`) into four worst-of-bucket tiers: 1-min (last 6 h), 10-min (6 h–2 d), 30-min (2 d–7 d), and 2-hour (7 d–30 d).

## Free-plan sizing

The 10 ms CPU limit is the main constraint on Free. Roughly 15 services / 25 check URLs fits comfortably at a 5-minute cron. Above that, raise `CRON_INTERVAL_MINUTES` (and `[triggers]`) or switch to Workers Paid.

Regardless of list size, the worker never launches more than `CHECK_BUDGET` subrequests per tick — it prioritizes services with active push alerts, then rotates through remaining services least-recently-checked first so nothing starves.

## Switching plans

Change `PLAN`, update `[triggers]` and `CRON_INTERVAL_MINUTES` to match, and redeploy. Derived state carries over automatically on the first cron tick:

- Charts and uptime rebuild from the `checks` table (`backfillRollup` on free; `buildChartFromDB` / `buildUptimeFromDB` on paid).
- The event timeline copies automatically between KV and D1 `blobs` when the new store is empty.

Keep retention in mind before switching:

- **Free → Paid**: rebuilt 30-day charts and uptime can only go back as far as free kept raw checks (7 days by default). Raise `HISTORY_RETENTION_DAYS` while still on free if you want a longer history ready before upgrading.
- **Paid → Free**: default retention drops from 30 days to 7 days, and the next cleanup tick permanently deletes older `checks` rows. Set `HISTORY_RETENTION_DAYS = "30"` alongside `PLAN = "free"` if you want to keep 30 days (this increases D1 rows scanned on cold dashboard loads).
