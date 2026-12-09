# Configuration

`uptime-tracker` splits configuration into two files, both gitignored in standalone deployments:

- **`src/config.ts`** — what to monitor (panels, services, labels, providers, GitHub workflows, DDNS clients). Copy from [`src/config.example.ts`](../src/config.example.ts).
- **`wrangler.toml`** — Cloudflare bindings, plan profile, and non-sensitive variables. Copy from [`wrangler.toml.example`](../wrangler.toml.example). Secrets are stored separately with `wrangler secret put`.

## Services and panels (`src/config.ts`)

`src/config.ts` exports `config: DashboardConfig` and `ddnsClients: DdnsClient[]` (see [`src/types.ts`](../src/types.ts) for the full types).

### `DashboardConfig`

| Field             | Required | Description                                                                                 |
| ----------------- | -------- | ------------------------------------------------------------------------------------------- |
| `panels`          | yes      | Array of `{ panel: string, services: ServiceConfig[] }` groups shown on the dashboard.      |
| `labels`          | no       | Tag definitions (`{ id, name, color }`) for cross-panel filtering. Use `[a-z0-9-]` for ids. |
| `providers`       | no       | Hosting provider badges keyed by id (`{ name, url?, icon?, color? }`). Inline SVG optional. |
| `flags`           | no       | Optional markup for `ServiceConfig.location` values. Unmatched values render as plain text. |
| `githubWorkflows` | no       | GitHub Actions workflows (`{ owner, repo, workflow, displayName? }`). Omit to hide panel.   |

### `ServiceConfig`

| Field           | Required | Description                                                                                                         |
| --------------- | -------- | ------------------------------------------------------------------------------------------------------------------- |
| `host`          | yes      | Hostname string, or an array of hostnames checked under one service entry (the first is the primary host).          |
| `name`          | no       | Display name (defaults to primary `host`).                                                                          |
| `https`         | no       | One or more HTTPS checks: a path string (`"/"`) or an `HttpCheckDetails` object. First HTTPS check feeds charts.    |
| `http`          | no       | One or more HTTP checks (e.g., to assert HTTP → HTTPS redirects).                                                   |
| `www`           | no       | `true` checks `http://www.<host>/` redirects to `https://<host>/`; `{ redirect }` asserts a custom target.          |
| `timeout`       | no       | Default check timeout in seconds (default `10`).                                                                    |
| `status`        | no       | Manual override: `'known-down'` (also suppresses downtime alerts) or `'known-up'`.                                  |
| `reason`        | no       | Note displayed alongside a `status` override and in the timeline.                                                   |
| `internal`      | no       | If `true`, Cloudflare edge checks and the event timeline skip this service (results can be posted to `/api/probe`). |
| `location`      | no       | Short location code or emoji (looked up in `config.flags`, or rendered as plain text).                              |
| `locationTitle` | no       | Tooltip text for `location`.                                                                                        |
| `provider`      | no       | Key into `config.providers`.                                                                                        |
| `link`          | no       | Direct URL for the provider badge (overrides `provider.url`).                                                       |
| `labels`        | no       | Array of label ids from `config.labels`.                                                                            |

`www` redirect checks are shown as a **WWW** pill on the service card and do not flip the service's overall up/down status.

### `HttpCheckDetails`

| Field      | Default | Description                                                                                              |
| ---------- | ------- | -------------------------------------------------------------------------------------------------------- |
| `url`      | —       | Path (e.g. `"/health"`) or full URL.                                                                     |
| `expect`   | `200`   | Expected HTTP status code. `200` accepts any `2xx`; any other code requires an exact match.              |
| `redirect` | —       | Expected `Location` header (exact or substring match) on a `3xx` response. Redirects are never followed. |
| `method`   | `'GET'` | `'GET' \| 'POST' \| 'PUT' \| 'DELETE' \| 'HEAD' \| 'OPTIONS'`.                                           |
| `headers`  | —       | Custom request headers.                                                                                  |
| `body`     | —       | Request body for `POST`/`PUT`.                                                                           |
| `timeout`  | `10`    | Timeout in seconds (overrides `ServiceConfig.timeout`).                                                  |

## Bindings, variables, and secrets

### Bindings (`wrangler.toml`)

| Type         | Binding        | Required | Purpose                                                                                |
| ------------ | -------------- | -------- | -------------------------------------------------------------------------------------- |
| D1           | `DB`           | yes      | Check history, DDNS log, push subscriptions, notification log, free-plan rollups.      |
| KV           | `KV`           | yes      | Paid-plan hot status and rollups; cost-monitor thresholds and pricing overrides.       |
| Rate limiter | `RATE_LIMITER` | no       | `[[ratelimits]]` binding for per-IP throttling of non-admins (recommended for public). |

### Environment variables (`[vars]` in `wrangler.toml`)

| Variable                 | Default                 | Purpose                                                                                             |
| ------------------------ | ----------------------- | --------------------------------------------------------------------------------------------------- |
| `PLAN`                   | `"paid"`                | `"free"` or `"paid"`. Selects budgets and storage backend. See [Cloudflare plans](plans.md).        |
| `CRON_INTERVAL_MINUTES`  | `1` (paid) / `5` (free) | Must match `[triggers] crons`. Drives cache TTLs, chart gap thresholds, and scheduled cadences.     |
| `CHECK_CONCURRENCY`      | `"25"` / `"6"`          | Concurrency pool `"max periodMs start increment"` (ramps from `start` to `max`).                    |
| `CHECK_BUDGET`           | `500` / `30`            | Maximum outbound check subrequests launched per cron tick.                                          |
| `HISTORY_RETENTION_DAYS` | `30` / `7`              | Days of raw check history kept in D1. Lowering this prunes older data on the next cleanup tick.     |
| `PUBLIC_DASHBOARD`       | unset                   | Set to `"true"` to enable read-only public status mode.                                             |
| `VAPID_PUBLIC_KEY`       | unset                   | Base64url 65-byte uncompressed P-256 public key for Web Push.                                       |
| `VAPID_SUBJECT`          | unset                   | `mailto:` or `https://` sender identifier for Web Push.                                             |
| `MAX_SUBSCRIPTIONS`      | `100`                   | Maximum push subscriptions accepted from non-admins (admins and re-subscribing devices are exempt). |
| `CF_ACCOUNT_ID`          | unset                   | Cloudflare account ID for hourly GraphQL Analytics polling.                                         |

### Secrets (`wrangler secret put <NAME>`)

| Secret               | Purpose                                                                                        |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| `DASHBOARD_PASSWORD` | Shared passphrase for admin login. Required for gated mode and for admin login in public mode. |
| `AUTH_SECRET`        | Random string signing session cookies. Required whenever `DASHBOARD_PASSWORD` is set.          |
| `VAPID_PRIVATE_KEY`  | Base64url 32-byte raw P-256 private key for Web Push.                                          |
| `SUBSCRIBE_PASSWORD` | Optional shared code a non-admin must enter once to subscribe to push notifications.           |
| `SECRET_SERVICES`    | Optional JSON array of direct-check services whose address is never exposed.                   |
| `GITHUB_TOKEN`       | GitHub PAT with `actions:read`, needed only for private repos in `config.githubWorkflows`.     |
| `CF_ANALYTICS_TOKEN` | Cloudflare API token with _Account Analytics: Read_ for the cost monitor.                      |
| `USAGE_TOKEN`        | Bearer token protecting `POST /api/usage`. Unset disables the endpoint (`503`).                |

## Authentication and public mode

| Mode               | Configuration                           | Anonymous visitors          | Admin                               |
| ------------------ | --------------------------------------- | --------------------------- | ----------------------------------- |
| **Open** (default) | nothing set                             | everything, admin included  | everyone                            |
| **Gated**          | `DASHBOARD_PASSWORD` + `AUTH_SECRET`    | `/login` only               | after login                         |
| **Public**         | the above + `PUBLIC_DASHBOARD = "true"` | read-only status + own push | after login, via the **Admin** link |

**Open mode grants full admin access to anyone who can reach the Worker**, including deleting history, viewing DDNS/cost/error pages, and managing push subscribers. For any internet-facing deployment, set:

```bash
wrangler secret put DASHBOARD_PASSWORD
wrangler secret put AUTH_SECRET
```

- Setting `DASHBOARD_PASSWORD` without `AUTH_SECRET` throws on startup instead of failing open.
- Sessions use an `HttpOnly`, `SameSite=Strict` (`Secure` over HTTPS) cookie (`uptime_auth`) signed with HMAC-SHA256 and valid for 1 year. Rotating `AUTH_SECRET` logs everyone out.
- Failed logins are throttled per `CF-Connecting-IP` in D1 (`login_attempts`): 10 failures lock out that IP for 15 minutes.
- In **public mode**, anonymous access is controlled by an allowlist in [`src/auth.ts`](../src/auth.ts): `/`, `/api/poll`, `GET /api/history`, and per-device push endpoints (`/api/subscribe`, `/api/unsubscribe`, `/api/notification-settings`). DDNS logs/lanes, cost data, `/errors`, `/subscriptions`, history deletion, `/api/probe`, and error stack traces stay admin-only. If `PUBLIC_DASHBOARD = "true"` without `DASHBOARD_PASSWORD`, admin routes return `404`.

### Rate limiting for public dashboards

A public dashboard allows anyone to invoke the Worker against your account's shared Cloudflare limits. To cap runaway clients, add a `[[ratelimits]]` binding named `RATE_LIMITER` in `wrangler.toml`:

```toml
[[ratelimits]]
name = "RATE_LIMITER"
namespace_id = "1001"
simple = { limit = 120, period = 60 } # period must be 10 or 60
```

Logged-in admins, static PWA assets, `/health`, and `/api/usage` are never rate-limited. If the binding is unset or errors, requests are allowed through. Cloudflare enforces limits per location and approximately, so leave headroom for shared NATs and open tabs polling periodically. If you use a custom domain, you can also add a Cloudflare zone rate-limiting rule and set `workers_dev = false` so the `workers.dev` URL cannot bypass it.

## Push notifications

Generate a VAPID keypair:

```bash
bunx web-push generate-vapid-keys
```

Set `VAPID_PUBLIC_KEY` and `VAPID_SUBJECT` in `wrangler.toml`, and store the private key as a secret:

```bash
wrangler secret put VAPID_PRIVATE_KEY
```

- **Per-device settings**: each browser subscribes from the dashboard and configures its own services, consecutive-failure threshold, recovery notices, and urgency from the bell buttons. New devices start with all services and recovery notices enabled; GitHub workflows stay opt-in.
- **Device identity**: each device authenticates settings requests by sending its unguessable push endpoint in the POST body (never in a URL).
- **Access controls**: set `SUBSCRIBE_PASSWORD` to require a one-time code from non-admins when subscribing (changing it does not remove existing devices — prune those on `/subscriptions`). `MAX_SUBSCRIPTIONS` caps total non-admin subscriptions (default `100`).
- **Admin-only alerts**: devices subscribed while logged in as admin (or in open/gated mode) are marked as admin devices. Only admin devices can receive DDNS and cost threshold alerts.
- **Per-tick budget**: deliveries are capped at `10`/tick on free and `500`/tick on paid (`pushBudget` in [`src/plan.ts`](../src/plan.ts)). Deferred service alerts retry on the next tick; one-shot events (DDNS, GitHub builds, cost thresholds) are not retried and log how many devices missed them. Expired subscriptions (`404`/`410`) are removed automatically.

## Secret services

Use `SECRET_SERVICES` when you want public uptime stats for a target whose IP or hostname should stay private (such as an origin server behind a CDN proxy):

```bash
wrangler secret put SECRET_SERVICES
```

Paste a JSON array:

```json
[
  {
    "id": "origin",
    "name": "Origin server",
    "panel": "Direct checks",
    "address": "203.0.113.10",
    "kind": "http",
    "host": "www.example.org",
    "path": "/",
    "redirect": "https://www.example.org/"
  },
  { "id": "db", "name": "Database port", "address": "203.0.113.11", "kind": "tcp", "port": 5432 }
]
```

| Field      | Applies to | Description                                                                            |
| ---------- | ---------- | -------------------------------------------------------------------------------------- |
| `id`       | all        | Required. Unique opaque id, 1–40 chars (`[a-z0-9-]`, starting with `[a-z0-9]`).        |
| `name`     | all        | Required. Public display name (max 80 chars). Do not put the address in it.            |
| `address`  | all        | Required. IP or hostname; IPv6 in brackets, `[2001:db8::1]`. Never stored or returned. |
| `kind`     | all        | Required. `"http"` (plain HTTP/1.1 request) or `"tcp"` (TCP connect check).            |
| `panel`    | all        | Optional panel name (existing or new). Defaults to `"Direct checks"`.                  |
| `labels`   | all        | Optional array of label ids from `config.labels`.                                      |
| `port`     | all        | Optional `1`–`65535` (not `25`). Defaults to `80` (`http`) or `443` (`tcp`).           |
| `timeout`  | all        | Optional `1`–`30` seconds. Defaults to `10`.                                           |
| `host`     | `http`     | Required for `http`. Sent as the `Host` header. Never stored or returned.              |
| `path`     | `http`     | Optional path starting with `/`, no whitespace. Defaults to `"/"`.                     |
| `expect`   | `http`     | Optional status `100`–`599`. Defaults to `200` (accepts any `2xx`).                    |
| `redirect` | `http`     | Optional expected `Location` substring on a `3xx` response.                            |

Secret services appear on the dashboard with a **DIRECT** pill (no hyperlink). Status, charts, uptime, timeline, and push notifications work normally using the opaque key `secret:<id>` and URL `secret://<id>`. Both `address` and `host` are scrubbed (`[hidden]`) from any error message before storage or logging. A malformed secret logs only entry index and field names (never values) and disables secret services without affecting other checks.

**Limits:**

- **Plain HTTP or TCP only**: Workers cannot `fetch()` raw IPs, and TLS to an IP fails certificate hostname verification, so probes use raw sockets (`cloudflare:sockets`). For HTTPS-only origins, an `http` probe asserting the HTTP → HTTPS `redirect` still verifies the origin web server.
- **Budget**: each probe counts as one subrequest and follows the same retry-on-glitch rule as normal checks.
- **Defense in depth**: hiding the IP in config does not protect an origin whose IP is already in public DNS history. Restrict the origin firewall to allowed ranges and confirm direct probes still pass afterward.

## Optional integrations

### GitHub Actions

List workflows in `config.githubWorkflows`. The dashboard displays native GitHub workflow badges; the cron handler polls the GitHub API (cached 5 minutes in memory) for the event timeline and for any workflow with push notifications enabled. Public repositories need no token; private repositories need `GITHUB_TOKEN` (`actions:read`).

### Cost monitor

Tracks hourly Cloudflare account usage via the GraphQL Analytics API (Workers requests and CPU ms, D1 rows read/written, KV reads/writes, R2 Class A/B operations) and checks spend thresholds against `usage_log`.

- Set `CF_ACCOUNT_ID` in `wrangler.toml` and `wrangler secret put CF_ANALYTICS_TOKEN` (token scope: _Account Analytics: Read_) to enable hourly Cloudflare polling. Leave `CF_ACCOUNT_ID` empty to skip polling.
- Spend thresholds are stored in KV under `cost:thresholds` (defaults are seeded on first read in [`src/cost/store.ts`](../src/cost/store.ts)). Pricing defaults live in [`src/cost/pricing.ts`](../src/cost/pricing.ts) and can be overridden via KV key `pricing:override`.
- **App usage ingest (`POST /api/usage`)**: accepts JSON token-usage reports authenticated with `Authorization: Bearer $USAGE_TOKEN` (returns `503` when `USAGE_TOKEN` is unset). Currently supports `provider: "gemini"` with the models listed in [`src/cost/pricing.ts`](../src/cost/pricing.ts).

### DDNS log

The worker can display and alert on dynamic-DNS activity written by an external updater into the shared D1 `ddns_log` table (schema in [`migrations/0002_ddns_log.sql`](../migrations/0002_ddns_log.sql)).

- List expected hostnames in `ddnsClients` in `src/config.ts`:
  ```ts
  export const ddnsClients: DdnsClient[] = [{ hostname: 'home.example.com', label: 'Home', heartbeat: true }];
  ```
- Set `heartbeat: true` for clients that check in periodically to enable staleness alerts (triggers after 1 hour without an `ip_change` or `no_change` row). Clients that only update on IP change should leave `heartbeat` false — IP-change alerts fire for any client.
- The DDNS dashboard panel renders only for admins and only when `ddns_log` contains entries.
