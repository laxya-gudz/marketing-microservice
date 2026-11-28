# 1. Product and current status

State as of 2026-11-28. "Verified" means checked on production with a real account.

## Who uses it and how

- Each customer business is a **Clerk organization**. Members have one of three roles:
  **admin** (connect accounts, change settings), **editor** (reply to customers, manage
  templates), **viewer** (read only). Personal accounts are off: everybody works inside an
  organization. Public sign-up is open (owner's decision).
- Production organizations today: **gudz** (the owner's business, the real one),
  **WhatsApp Test** (used to test WhatsApp) and **VISHESH's Organization**.
- All three report in **INR** and **Asia/Kolkata** time. New organizations start that way; an
  admin can change it on the Organization page.
- The owner worked directly on production: connect real accounts, test, release, repeat.

## Pages (all under https://marketing-microservice.vercel.app)

| Page                                | What it shows                                                                    |
| ----------------------------------- | -------------------------------------------------------------------------------- |
| `/` Overview                        | Paid-ads KPIs, trend, spend by platform, top campaigns                           |
| `/campaigns`, campaign and ad group | Campaign table and drill-down                                                    |
| `/breakdowns`                       | Results by platform, account or placement                                        |
| `/conversions`                      | Conversions by action type and attribution window                                |
| `/accounts`                         | Linked ad accounts, health, coverage, last sync                                  |
| `/social`                           | Instagram organic (account KPIs, daily chart, posts) and its post page           |
| `/social?platform=youtube`          | YouTube channel: totals, daily chart, videos (last 28 days / lifetime)           |
| `/social/youtube/videos/[videoId]`  | One YouTube video's analytics                                                    |
| `/inbox`                            | One inbox for WhatsApp and Instagram conversations; saved replies                |
| `/whatsapp/...`                     | WhatsApp conversations, settings (connect a number), message templates           |
| `/instagram/messages/...`           | Instagram DMs, settings (turn DMs on/off), templates (buttons, cards)            |
| `/connections`                      | Connect / reconnect / disconnect Google Ads, Meta Ads, Instagram, YouTube        |
| `/organization`                     | Reporting currency and time zone; members, invitations and roles (Clerk)         |
| `/sign-in`, `/sign-up`              | The app's own sign-in pages (the site address `/` opens sign-in when signed out) |
| `/privacy`, `/data-deletion`        | Public legal pages required by Meta and Google                                   |

Money is always shown in the organization's reporting currency. Conversion uses the `fxRates`
table, which is filled by hand (no automatic exchange-rate feed yet). Where a rate is missing the
app says so instead of guessing.

## Integration status

| Integration           | Status                                                                                                                                                                                                                                                                                                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Google Ads**        | Built and deployed. Real Google sign-in and account discovery verified. No real, active ad account is linked yet (the accounts found were closed test accounts), so the sync has not run on real spend.                                                                                                                                                                        |
| **Meta Ads**          | Built and deployed (read-only, permission `ads_read`). **App Review in progress** for `ads_read` and the Marketing API Access Tier; Meta requires 500 successful API calls in 15 days first, so a real ad account must be connected and syncing.                                                                                                                               |
| **Instagram organic** | Built and deployed for the "Unified Login" connection type (2026-11-10). Needs `instagram_manage_insights` added to the Meta login configuration, then a reconnect; until then the page explains this. Real data not yet seen.                                                                                                                                                 |
| **Instagram DMs**     | Verified: a real DM received and answered on 2026-11-03. Works only for Instagram users with a role on the Meta app until App Review (Advanced Access) is approved. Human Agent (7-day reply window) is built but switched off until approval. Instagram templates (buttons, cards) are built; a real send is untested.                                                        |
| **YouTube organic**   | Verified on 2026-10-28 with a real channel (connect, sync, dashboard, disconnect). Per-video analytics (added 2026-11-10) not yet seen on a real channel. The Google consent screen is in "Testing", so a connection expires every 7 days until it is published.                                                                                                               |
| **WhatsApp**          | Verified: real inbound and reply on production (2026-11-03) after the WhatsApp Meta app was published. Template management, saved replies and the locked reply box after 24 hours are built; a real template send has not been tested yet. Onboarding other businesses needs Meta's Tech Provider App Review (open). Numbers also used in the WhatsApp Business app: untested. |

Details and next steps for each: [07-open-items.md](07-open-items.md).

## Demo video

A 2½-minute narrated demo (1080p, English subtitles, made-up data) was made on 2026-11-25 for
YouTube and a portfolio. It and the scripts that produced it are in `out/demo-video/` on the
previous owner's PC only (the folder is ignored by git): `gudz-marketing-demo.mp4`,
`gudz-marketing-demo-clean.mp4`, `gudz-marketing-demo.srt`, and the pipeline (`script.json`
narration, `tts.py` voice with edge-tts, `record.mjs` Playwright recording, `assemble.py` final
cut). It uses a local demo organization and made-up answers, so it shows no real customer
data. Ask the previous owner for a copy.
