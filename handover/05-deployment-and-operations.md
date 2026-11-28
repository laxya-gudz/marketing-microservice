# 5. Deployment and operations

## Production at a glance

| Part    | Where                                                                                                                                                                              |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Website | Vercel project `marketing-microservice` → https://marketing-microservice.vercel.app                                                                                                |
| Backend | Convex project `marketing-microservice`, production deployment `steady-loris-267` (`https://steady-loris-267.convex.cloud`, HTTP routes on `https://steady-loris-267.convex.site`) |
| Sign-in | Clerk application (development instance, see [06](06-accounts-and-access.md))                                                                                                      |
| Code    | GitHub `Vishesh-Gudz/marketing-microservice`, branch `main`                                                                                                                        |

There is **no staging**. A Convex staging project (`gallant-bear-543`) exists but has not been
used since 2026-10-22.

Public HTTP routes on the Convex site URL (registered in Meta and Google dashboards):

- `/oauth/callback`: OAuth return for Google Ads, Meta Ads, Instagram and YouTube
- `/whatsapp/webhook`: WhatsApp Cloud API webhook
- `/instagram/webhook`: Instagram messaging webhook (plus Instagram deauthorize and
  data-deletion callbacks)

## How to release

Production is whatever is on `main`. Release in this order:

1. All checks green locally (see [04](04-local-development.md#checks-before-every-commit)).
2. **If anything under `convex/` changed, deploy the backend first.** The website may call new
   backend functions, so the backend must be live before the website.
   ```bash
   npx convex deploy --dry-run --yes   # shows schema/index changes, activates nothing
   npx convex deploy --yes             # deploys to production
   ```
   `npx convex deploy` without a deploy key targets the **production** deployment of the project
   you are logged in to (`npx convex login`). Read the dry-run output: it lists added or deleted
   indexes.
3. Push to `main` (fast-forward from your feature branch). Vercel builds and deploys the website
   automatically; CI runs in parallel on GitHub.
4. Check: the Vercel deployment succeeded, both CI checks are green, and the live site works.

To check which backend functions are live: `npx convex function-spec --prod`.

If a release needs a data change (for example the one-time currency switch in 4e89adf), it is an
internal Convex function run once after the backend deploy, first as a dry run:

```bash
node node_modules/convex/bin/main.js run --prod admin/orgDefaults:switchUntouched '{"dryRun":true}'
```

(On Windows, call `node node_modules/convex/bin/main.js` instead of `npx convex` when passing JSON
arguments; `npx` breaks the quotes.)

## Production settings (Convex environment variables)

Set in the Convex dashboard (production deployment → Settings → Environment variables) or with
`npx convex env set --prod`. Names only; values are secret. Full list with explanations in
`.env.example` and the docs of each area.

| Variable                                                                | Purpose                                                                                |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `AUTH_ISSUERS`                                                          | JSON list of trusted sign-in issuers (the Clerk instance). Required before any deploy. |
| `TOKEN_ENCRYPTION_KEYS`                                                 | Keys that encrypt stored platform tokens. Never lose or change without a migration.    |
| `PROVIDER_MODE`                                                         | `live` in production (`mock` uses fake data).                                          |
| `OAUTH_CONNECTIONS_ENABLED`                                             | Exactly `true` lets organizations connect platforms.                                   |
| `META_APP_ID`, `META_APP_SECRET`, `META_LOGIN_CONFIG_ID`                | Meta Ads app and its Facebook Login for Business configuration                         |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`                              | Google Ads OAuth client                                                                |
| `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`                            | YouTube OAuth client (a separate Google Cloud project on purpose)                      |
| `INSTAGRAM_APP_ID`, `INSTAGRAM_APP_SECRET`, `INSTAGRAM_LOGIN_CONFIG_ID` | Instagram Meta app; the config id switches on Unified Login mode                       |
| `INSTAGRAM_MESSAGING_ENABLED`                                           | `true` enables Instagram DMs                                                           |
| `INSTAGRAM_WEBHOOK_VERIFY_TOKEN`, `INSTAGRAM_WEBHOOK_APP_SECRET`        | Instagram webhook verification and signatures                                          |
| `INSTAGRAM_HUMAN_AGENT_ENABLED`                                         | Off until Meta approves Human Agent; then exactly `true`                               |
| `WHATSAPP_APP_ID`, `WHATSAPP_ES_CONFIG_ID`                              | WhatsApp Meta app and its Embedded Signup configuration                                |
| `WHATSAPP_APP_SECRET`, `WHATSAPP_WEBHOOK_VERIFY_TOKEN`                  | WhatsApp webhook; leaving them unset is the kill switch                                |
| `WHATSAPP_CONNECTIONS_ENABLED`                                          | `true` lets organizations connect WhatsApp numbers                                     |

Must **not** be set on production: `META_OAUTH_REDIRECT_ORIGIN` (local development only),
`INSTAGRAM_CALLBACK_APP_SECRET` (see `docs/instagram-messaging.md`), `GOOGLE_ADS_DEVELOPER_TOKEN`
(no longer used).

Vercel environment variables: `NEXT_PUBLIC_CONVEX_URL` (the production Convex URL, no trailing
dot), `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` (server-only).

## Checking production

- **Logs:** Convex dashboard → production → Logs, or
  `timeout 40 npx convex logs --prod --history 200` (the command does not stop on its own).
- **Errors:** production responses always say "Server Error"; the real error code is in the
  error's `data` field (and in the logs).
- **Data:** Convex dashboard → Data. Be careful: this is the live database of real customers.
- **Scheduled jobs:** `convex/crons.ts` (sync planner every 15 minutes, token refresh,
  connection health, webhook recovery and retention, data-deletion processing).
- **Forcing a sync** (operator functions in `convex/sync/admin.ts`): see `docs/sync.md`.
- **WhatsApp operator tasks** (registering a number, re-queueing a failed webhook event):
  [`docs/whatsapp.md`](../docs/whatsapp.md).

## Rollback

Revert the commit on `main` and push (Vercel redeploys). For backend changes, check out the
previous good commit and run `npx convex deploy` from it. Schema changes that removed fields or
tables cannot simply be rolled back: read the dry-run output before every backend deploy.
