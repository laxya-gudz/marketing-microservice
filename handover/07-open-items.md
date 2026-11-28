# 7. Open items, pending reviews and known issues

State as of 2026-11-28, roughly in priority order.

## Waiting on Meta and Google (no code needed)

1. **Meta Ads App Review** (Ads app 1119753127422579): request only `ads_read` and the Marketing
   API Access Tier (`public_profile` is automatic). Meta requires **500 successful Marketing API
   calls in the last 15 days with under 15% errors** before submitting: connect a real ad account
   on Connections and let it sync for a few days. Allowed-usage texts were drafted; the
   screencast (connect → allow → link → numbers on Overview/Campaigns) is still to record. Also
   trim the Facebook Login for Business configuration to `ads_read` only.
2. **Instagram organic analytics:** add `instagram_manage_insights` to the Instagram app's login
   configuration (2144265229797946), remove the permissions the app does not use
   (`instagram_manage_comments`, `instagram_content_publish`, `ads_management`, `ads_read`), then
   reconnect Instagram on Connections. The first real sync has not been seen yet.
3. **Instagram App Review** (Advanced Access) for `instagram_basic`, `instagram_manage_messages`,
   `instagram_manage_insights` and the Human Agent feature. Until approved, DMs arrive only from
   accounts with a role on the app. Ready-made texts and a screencast script:
   [`docs/instagram-app-review.md`](../docs/instagram-app-review.md). After approval set
   `INSTAGRAM_HUMAN_AGENT_ENABLED=true` in production Convex.
4. **WhatsApp Tech Provider App Review** (step 2 after business verification) to onboard other
   businesses' numbers. Coexistence with the WhatsApp Business app needs the extra webhook fields
   (`smb_message_echoes`, history, `smb_app_state_sync`) ticked and a real test.
5. **YouTube:** publish the Google OAuth consent screen ("Testing" → "In production"); in Testing,
   connections expire every 7 days. Reconnect the channel if it is not connected.
6. **Google Ads:** link a real, active ad account to see a real sync. Google may ask for OAuth app
   verification and a higher API access level before other businesses can connect.

## Product and engineering

- **Clerk production instance:** production still uses Clerk's development instance (limits and
  "Development mode" badge). A production instance needs an owned domain (not `vercel.app`):
  buy/assign a domain, create the production instance, update `AUTH_ISSUERS`, the Vercel keys and
  the Meta/Google redirect and privacy URLs.
- **Root `README.md` is outdated** (it predates Clerk sign-in and the real providers).
- **Service name:** `lib/legal/company.ts` still says "Marketing Microservice" while the product
  is called "Gudz Marketing"; the Clerk sign-in card title comes from the Clerk app name.
- **Exchange rates** are entered by hand in the `fxRates` table; there is no automatic feed.
- **Inbox:** list previews, unread state and search need backend work.
- **YouTube video page** opened with an Instagram post id shows a generic "Invalid filters" error
  instead of "not found".
- **Broken doc link:** `docs/providers/meta.md` and `scripts/meta-g1-spike.mjs` reference
  `docs/providers/meta-g1.md`, which does not exist.
- **Planned, not started:** Facebook Messenger inbox (M1–M6), the `packages/marketing-client` SDK,
  a re-encrypt job for retiring old encryption keys.

## Unverified with real accounts (marked PROVISIONAL in docs and code)

Treat these as assumptions until checked on production:

- Meta Ads metric mappings (the R1–R20 list in `docs/providers/meta.md`); a full real Meta Ads
  sync has not been reported yet.
- Instagram organic through Unified Login: that a system-user token reads insights without
  `pages_read_engagement`, and the response shapes (`docs/providers/instagram.md`).
- Instagram messaging details tagged `[assume]` (send endpoint details, template send).
- YouTube per-video report behaviour (top-200 cap, YR1–YR16 in `docs/providers/youtube.md`).
- WhatsApp coexistence and partner-removal handling (`docs/whatsapp.md`).
- Editor and viewer roles have only been tested with automated tests, not real sessions.

## Tests

- `tests/e2e/dashboard-data.spec.ts:23` always fails locally (seeded data ends 2026-10-21).
- Occasional timeouts in slow suites on a busy machine: run Vitest with `--maxWorkers=3`.
- The Google Ads Connections journey fails when re-run within the same 15-minute planner slot.
