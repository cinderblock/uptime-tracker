# uptime-tracker

Self-hosted uptime monitoring, status dashboard, and Web Push alerts on Cloudflare Workers. Runs on either the **Workers Free ($0/mo)** or **Workers Paid ($5/mo)** plan using one Worker, one D1 database, and one KV namespace — no servers or third-party monitoring services.

## What it does

- **Health checks** — HTTP/HTTPS status and redirect checks, `www` → apex verification, and optional direct HTTP/TCP probes (`SECRET_SERVICES`) whose target addresses stay out of config and UI. Budget-aware scheduling prioritizes alerted and stale services so large lists degrade gracefully.
- **Status dashboard** — live status, 24h/7d/30d uptime, latency charts, cross-service state-change timeline, label filters, dark/light theme, and installable PWA.
- **Access modes** — open (local/private), passphrase-gated, or public read-only status page with admin login and optional per-IP rate limiting.
- **Web Push alerts** _(optional)_ — zero-dependency RFC 8291/8292 VAPID push notifications with per-device service selection, failure thresholds, recovery notices, and urgency.
- **Optional panels** — GitHub Actions workflow badges and build-failure alerts, hourly Cloudflare usage/cost monitoring, and external DDNS log tracking.

## Quick start

Prerequisites: [Bun](https://bun.sh/) and a Cloudflare account (`wrangler login`).

```bash
git clone https://github.com/cinderblock/uptime-tracker
cd uptime-tracker
bun install

# 1. Create Cloudflare resources
wrangler d1 create UPTIME_DB
wrangler kv namespace create KV

# 2. Configure (both files are gitignored)
cp wrangler.toml.example wrangler.toml   # paste database_id and KV id
cp src/config.example.ts src/config.ts   # list the services to monitor

# 3. Apply D1 migrations and deploy
bun run migrate
bun run deploy
```

**Using the Free plan?** `wrangler.toml.example` defaults to `PLAN = "paid"`. Before deploying to a Free account, set `PLAN = "free"`, `CRON_INTERVAL_MINUTES = "5"`, `CHECK_CONCURRENCY = "6"`, and `crons = ["*/5 * * * *"]` in `wrangler.toml`. See [Cloudflare plans](docs/plans.md) for how the two profiles differ.

**Lock down public deployments.** Without a password, the dashboard starts in **open mode** where anyone can view admin pages and delete history. Set a passphrase and signing secret before exposing it on the internet:

```bash
wrangler secret put DASHBOARD_PASSWORD
wrangler secret put AUTH_SECRET
```

Add `PUBLIC_DASHBOARD = "true"` under `[vars]` in `wrangler.toml` if you want a read-only public status page with an **Admin** login link.

## Using it from your own project

To keep your `wrangler.toml` and service list in your own git repository instead of forking this one, vendor `uptime-tracker` (git submodule, `git subtree`, or path dependency) and call `createWorker`:

```ts
// src/index.ts
import { createWorker } from '../vendor/uptime-tracker/src/index';
import { config, ddnsClients } from './config';

export default createWorker({ config, ddnsClients });
```

Point `main` in your `wrangler.toml` at your entry file and deploy from your repo. `src/index.ts` is the library and never imports `./config`; only `src/worker.ts` does.

## Documentation

- [**Configuration**](docs/configuration.md) — `src/config.ts` options, `wrangler.toml` bindings/vars/secrets, authentication and public mode, Web Push, secret services, and optional integrations (GitHub Actions, cost monitor, DDNS).
- [**Cloudflare plans**](docs/plans.md) — Free vs. Paid profiles, storage trade-offs, sizing, and switching plans.
- [**Architecture**](docs/architecture.md) — source layout, cron lifecycle, D1 write optimization, read memoization, and request routing.

## Development

```bash
bun run dev        # wrangler dev --remote (resolves D1/KV names from wrangler.toml)
bun run dev:local  # local wrangler dev
bun run test       # unit + SQLite migration tests (seeds src/config.ts if missing)
bun run typecheck  # TypeScript check
```

## License

MIT — see [LICENSE](LICENSE).
