# 2. Architecture

The decisions behind each part are recorded in [`docs/adr/`](../docs/adr/) (0001–0022). This page
is the overview.

## Stack

| Layer              | Technology                                                                                                            |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Frontend           | Next.js 16.3 (App Router, Turbopack, React 19, React Compiler), Tailwind CSS v4, shadcn/Radix, lucide icons, Recharts |
| Backend + database | Convex (queries, mutations, actions, scheduled jobs, HTTP routes for webhooks and OAuth callbacks)                    |
| Sign-in            | Clerk (organizations and roles); Convex verifies Clerk's `convex` JWT on every call                                   |
| Hosting            | Vercel (frontend, auto-deploys `main`), Convex cloud (backend, deployed by hand)                                      |
| Tests              | Vitest (+ convex-test in-memory backend), Playwright (+ axe accessibility checks)                                     |
| Runtime            | Node 22.12 or newer                                                                                                   |

> **Next.js 16 is newer than most documentation and AI models know.** Read the guides in
> `node_modules/next/dist/docs/` before changing routing or config (see `AGENTS.md`). For example
> "middleware" is now `proxy.ts`, and route params are async.

## Repository layout

```
app/                Next.js pages. (dashboard)/ = signed-in pages, (dashboard)/(inbox)/ = inbox
                    workspace; sign-in, sign-up, session-tasks, privacy, data-deletion are public
components/         UI: dashboard/ (views per page), shell/ (sidebar, top bar, command palette,
                    phone dock), brand/, ui/ (shadcn), legal/
lib/                Client-side logic: analytics formatting, auth mode, inbox, org settings, legal
convex/             The backend (below)
  schema.ts         Composed from convex/tables/*
  v1/               THE public API the frontend uses (versioned, typed DTOs in v1/dto/)
  providers/        Pure adapters per platform: meta/, google/, instagram/, youtube/, mock/, social/
  sync/             Sync engine: planner (cron, every 15 min), runs, workers, guards, upsert
  analytics/        Query-time KPIs, periods, currency conversion, coverage; organic/ for IG + YouTube
  connections/      OAuth flow, encrypted credential store, token refresh, asset discovery
  whatsapp/         Webhook, ingest, sending, Embedded Signup, templates, retention
  instagram/        DM messaging (webhook, sending, templates) and data-deletion callbacks
  tables/           Table definitions; lib/ shared server helpers (tenancy, audit, crypto, errors)
  http.ts, crons.ts HTTP routes (OAuth callback, webhooks) and scheduled jobs
proxy.ts            Next.js 16 "proxy": Clerk session + redirects to /sign-in (not a security boundary)
scripts/            dev-auth (local JWT issuer), dev-seed (mock data), guards, Google Ads tester
tests/              unit/ fixtures, lint/ (import-boundary guards), live/, e2e/ and revamp/ (Playwright)
docs/               Detailed docs and ADRs (see below)
packages/           marketing-client: a planned SDK, README only
```

## Key ideas

- **Tenancy from the verified token (ADR 0002).** Every Convex function gets the organization
  from the signed-in user's verified JWT, never from arguments. Every row carries `orgId`, and
  reads go through tenancy helpers (`getOwned`, org-scoped indexes). A record from another
  organization is reported as "not found".
- **One canonical data model (ADR 0003).** All platforms map into the same tables (ad accounts,
  campaigns, ad groups, ads, daily metrics; social accounts, posts, snapshots). Analytics never
  knows which platform it reads.
- **Providers are pure adapters (ADR 0004, `docs/providers/architecture.md`).** Each platform is
  a self-contained module with an allowlist of the exact API requests it may make, strict
  response validation, and a mock twin. `PROVIDER_MODE` (`mock` or `live`) chooses which runs.
- **Connections and credentials (ADR 0005, `docs/security/credentials.md`).** OAuth tokens are
  encrypted at rest (`TOKEN_ENCRYPTION_KEYS`); only the credential store module reads them.
  Disconnect revokes at the platform when possible and records the outcome in the audit log.
- **Sync engine (ADR 0006).** A cron planner runs every 15 minutes, plans initial, hourly,
  daily-lookback and backfill runs per account, and workers fetch pages through the providers.
  Guards reject anything malformed; nothing half-written becomes visible.
- **Analytics at query time (ADR 0007).** Totals, KPIs and currency conversion are computed by
  the server when asked; the UI only formats. Unknown is never shown as zero.
- **The frontend only talks to `convex/v1`** (ADR 0008). Lint tests in `tests/lint/` enforce the
  boundaries (for example no metric arithmetic in the UI, no SDK imports outside the adapter).
- **Messaging (ADR 0013–0015, 0017–0022).** WhatsApp and Instagram webhooks land in Convex HTTP
  routes, are verified by signature, stored, and shown in one inbox. Sending respects Meta's
  24-hour window (templates outside it, optional 7-day Human Agent for Instagram).
- **Audit log.** Settings changes, connects, disconnects and system jobs write audit entries.

## Where to read more

| Topic                     | Doc                                                                                                |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| Local setup               | [`docs/setup.md`](../docs/setup.md)                                                                |
| Data model                | [`docs/data-model.md`](../docs/data-model.md)                                                      |
| Connections               | [`docs/connections.md`](../docs/connections.md)                                                    |
| Sync                      | [`docs/sync.md`](../docs/sync.md)                                                                  |
| Analytics and currency    | [`docs/analytics.md`](../docs/analytics.md)                                                        |
| Dashboard and routes      | [`docs/dashboard.md`](../docs/dashboard.md)                                                        |
| Auth (Clerk, JWT issuers) | [`docs/api/auth.md`](../docs/api/auth.md), [`docs/api/conventions.md`](../docs/api/conventions.md) |
| Each provider             | [`docs/providers/`](../docs/providers/) (meta, google-ads, instagram, youtube, how to add one)     |
| WhatsApp                  | [`docs/whatsapp.md`](../docs/whatsapp.md)                                                          |
| Instagram DMs             | [`docs/instagram-messaging.md`](../docs/instagram-messaging.md)                                    |
| Instagram App Review kit  | [`docs/instagram-app-review.md`](../docs/instagram-app-review.md)                                  |

The root `README.md` predates sign-in with Clerk and the real providers; where it disagrees with
`docs/` or this folder, `docs/` and this folder are current.
