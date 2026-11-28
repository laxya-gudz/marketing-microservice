# Reporting currency plan (C1, revised)

Asked 2026-11-09: "fix the currency thing … currently it is not correct", then "keep currency INR
and Indian Standard time", then chose **"Default + settings"**: new organizations start on INR and
IST, existing organizations still on the untouched USD/UTC are switched once, and the
Organization page gets a card so it can still be changed later.

## Diagnosis (from the code)

1. Every organization is created with reporting currency **USD** and time zone **UTC**
   (`ORG_DEFAULTS` in `convex/lib/tenancy.ts`) and **nothing in the app lets anyone change them**.
   The API exists and is safe (`v1/orgs:updateSettings`: admins only, validates ISO 4217 codes
   and IANA zones, audited as `org.settings.updated`), but no screen calls it.
2. Exchange rates are a manual table (`fxRates`, filled only by an operator command; no automatic
   feed). With ad accounts in INR and a USD reporting currency, totals cannot be converted: the
   top bar says USD while amounts show in ₹, with a "conversion incomplete" warning, and
   "Multiple currencies" / no chart when accounts differ.
3. UTC also sets "today", the date presets and every inbox time, 5½ hours behind India.

Not confirmed: which currency the "gudz" ad accounts use and whether any rates exist on prod (my
read-only production check was blocked by the permission rules).

## Changes

### Backend (small)

1. `ORG_DEFAULTS` becomes `{ reportingCurrency: "INR", timezone: "Asia/Kolkata" }`: every
   organization created from now on starts on INR and IST.
2. A one-time internal command, `admin/orgDefaults:switchUntouched({ dryRun })`, for organizations
   that are on **USD and UTC** and have **never had their settings changed** (no
   `org.settings.updated` entry in their audit log): sets INR and Asia/Kolkata, writes one
   `org.settings.updated` audit entry each (actor `system:org-defaults`, from/to recorded), and
   returns the count and ids. `dryRun: true` changes nothing and lists who would change. Internal
   only (no public function, no API change), run from the CLI.
3. No schema, API contract, permission or environment change. Analytics days stay per ad account;
   the org time zone only sets "today", presets and displayed times, as today.

### Frontend

4. **Reporting card on `/organization`** (above Clerk's members profile):
   - **Reporting currency**: common ones first (INR, USD, EUR, GBP, AED, SGD, AUD, CAD), then every
     ISO 4217 code the browser knows, with names ("INR · Indian rupee").
   - **Time zone**: IANA zones with their offset ("Asia/Kolkata · GMT+5:30"), the browser's zone
     first.
   - "Your ad accounts report in INR." from the connected accounts, with **Use INR** when it
     differs from the current choice.
   - **Save** sends only changed fields; inline success and fixed-word errors. Editors and viewers
     see the values read-only ("Only admins can change these."). The name stays Clerk's.
5. **Top-bar currency badge** links to the card (`/organization#reporting`).
6. **The "conversion incomplete" warning** adds, when every account in view uses one other
   currency: "Your accounts all report in INR. Use INR as the reporting currency to see totals
   without exchange rates." with a link to the card (admins) or "Ask an admin …" (others).

### Tests and local data

7. The local seed (`scripts/dev-seed.mjs`) pins the dev organization to **USD/UTC** after creating
   it: its made-up accounts use USD, IDR and JPY, and every screenshot, e2e test and CI smoke run
   is recorded on USD/UTC. The real default only affects real organizations.
8. Unit: defaults on a new org, the switch command (dry run; switches only untouched USD/UTC orgs;
   skips orgs with a settings audit entry or other values; audits each; idempotent), the card,
   badge link and warning hint. Revamp: `/organization` at 1440 and 375 px, axe on the card (admin
   and viewer). Full validation as usual (unit, revamp, e2e with the known
   `dashboard-data.spec.ts:23`, typecheck, lint, prettier, build, diff check, leak scan, JS size).
9. Docs: `docs/analytics.md` (Currency) and `docs/api/conventions.md` note the defaults and the
   one-time switch.

## Deploy (each step on your word)

1. Commit on `feat/org-reporting-settings`.
2. **Convex prod first** (backend changed): `npx convex deploy`.
3. **Dry run on prod**: `npx convex run --prod admin/orgDefaults:switchUntouched '{"dryRun":true}'`;
   I show you which organizations would switch (names and ids).
4. **Switch on prod** after your OK: the same with `dryRun: false`.
5. Fast-forward `main`, push (Vercel), check Vercel and CI.

If the permission rules block the production steps for me (they blocked a production read today),
I give you the exact commands to run instead.

Expected result for "gudz": INR in the top bar, totals in ₹ with no warning when every account
is INR, dates and inbox times in IST. If an account reports in another currency, its amounts
still need exchange rates (shown per currency, never added), and the card says so.

## Not in this fix

- An automatic exchange-rate feed (only needed to add up accounts in different currencies).

## Decisions (recommended answers assumed unless you change them)

1. Card on `/organization`, badge links there: **yes**.
2. Time zone in the same card: **yes**.
3. Warning's "use INR" hint: **yes**.
4. Currency list: **common first, then all**.
5. Automatic exchange rates: **later, separate**.
6. Pin the local dev org to USD/UTC so screenshots stay stable: **yes**.
7. One phase C1, commit and each deploy step on your word: **yes**.
