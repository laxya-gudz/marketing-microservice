# Plan: Instagram organic + YouTube video analytics (O1–O4)

Date: 2026-11-09. Branch: `feat/organic-analytics` from main 4e89adf. Planning only; nothing changed yet.

## What is wrong today

### Instagram organic (/social)

- Production connects Instagram through Meta "Unified Login" (system-user token, graph.facebook.com/v26.0).
- That mode was built for direct messages only. Organic sync is switched off for it on purpose:
  - `convex/connections/socialAssets.ts:207-213` gives the linked account no sync schedule;
  - `convex/sync/planner.ts:150-156` parks any leftover schedule.
- Result: the account appears on /social, but no data is ever fetched. The page says "History loading… Values appear once it completes" and "Data not synced" forever, and every KPI shows "—". Nothing tells the user why.
- The Meta login configuration grants only `instagram_basic` + `instagram_manage_messages` (plus comments/publish/ads). Insights need `instagram_manage_insights` (Meta docs, Facebook-login path). It is not in the configuration and not checked anywhere in code.
- The metric requests themselves are correct for the current API: `views`, `reach`, `total_interactions`, `likes`, `comments`, `shares`, `saves`/`saved`, `replies`, `profile_links_taps`, `accounts_engaged`, `follows_and_unfollows` (follow_type). No deprecated metric (impressions, plays, video_views, profile_views) is requested. So data will be correct once it flows.

### YouTube (/social?platform=youtube)

- The only Analytics API report is channel-level by day (`dimensions=day`). Nothing is fetched per video.
- Per video the app stores only lifetime views, likes and comments from the Data API, and only for videos from the last 90 days.
- The page has no KPI totals, no chart, no subscriber count and no per-video page. `v1/youtubeAnalytics:video` (capture history) exists but nothing calls it.
- Prod: the last verified channel was disconnected on 2026-10-28 during the disconnect test. If no channel was reconnected since, the page shows "No channel connected". The Google consent screen is still in Testing mode, so refresh tokens expire after 7 days and the channel needs reconnecting weekly until the app is published.

## Plan

### O1 — Instagram organic sync for Unified Login (backend)

- New Unified organic transport on `graph.facebook.com/v26.0`, exact allowlisted routes, no SDK (the SDK stays Instagram-Login only):
  - profile: `GET /{ig-id}?fields=id,username,name,followers_count,media_count`
  - media list: `GET /{ig-id}/media?fields=id,caption,media_type,media_product_type,permalink,timestamp&limit=…&after=…`
  - post insights: `GET /{media-id}/insights?metric=likes,comments,saved,shares,reach,views,total_interactions&period=lifetime` (STORY/AD still skipped; one request per post instead of three)
  - account insights: the same two day requests as today (`period=day&metric_type=total_value`, plus `follows_and_unfollows` by `follow_type`)
  - never `total_*` (ad-inclusive) metrics, never deprecated metrics.
- Same mapping, tables and windows as the Instagram Login path, so /social, the KPIs, the chart and the posts table work unchanged.
- Gate: a Unified connection syncs only when its granted scopes include `instagram_manage_insights`. Without it the account stays parked (no failing runs, no reconnect banner).
- Linking a Unified account with the permission creates the sync schedule; a parked one resumes on the next planner tick after reconnect.
- PROVISIONAL (no real-account evidence yet): that a system-user token reads insights without `pages_read_engagement`; account type stays "business".

### O2 — Instagram: say why data is missing (frontend + additive v1 field)

- `v1/socialAccounts` gains an additive `organicSync: "active" | "insights_permission_missing"` derived from the connection (no schema change).
- /social shows a notice instead of "History loading" when the permission is missing: "Instagram analytics need the insights permission. Add instagram_manage_insights to the Meta login configuration, then reconnect Instagram on Connections." Admin gets a link to /connections.

### O3 — YouTube per-video analytics (backend)

- One new allowlisted Analytics report per window: `ids=channel==MINE&dimensions=video&metrics=views,estimatedMinutesWatched,averageViewDuration,averageViewPercentage,likes,comments,shares,subscribersGained,subscribersLost&sort=-views&maxResults=200&startDate&endDate`. Same scope (`yt-analytics.readonly`), so no reconnect is needed.
- Two windows, fetched on initial and daily lookback runs: last 28 days (ending at the 3-day reporting delay) and lifetime (from the oldest upload). Top 200 videos by views per window; others show "not in YouTube's top 200".
- New table `youtubeVideoAnalytics` (org, account, post, window, from, to, the 9 metrics, syncedAt), replaced per window. Removed with the channel on disconnect (purge).
- v1: `videos` and `video` return `analytics.last28` and `analytics.lifetime` per video; `channelDays` gains server-computed range totals (views, watch time, likes, comments, shares, subscribers gained/lost/net, average view duration = watch time ÷ views) plus the current subscriber count.

### O4 — YouTube page (frontend)

- KPI strip for the range: subscribers now, views, watch time (hours), average view duration, net subscribers, likes, comments, shares.
- Daily chart (views / watch time / net subscribers).
- Videos table: views, watch time, avg view duration, avg % viewed, likes, comments, shares, subscribers gained, with a Last 28 days / Lifetime switch; rows open a video page.
- New video page `/social/youtube/videos/[videoId]`: both windows side by side, lifetime-count capture history chart, Watch on YouTube link.
- Phone/tablet layouts, screenshots 375–1440, axe checks, same look as the rest of the app.

## Decisions (recommended first)

1. Instagram: build Unified organic sync (O1+O2) — or only the honest notice (O2).
2. YouTube windows: last 28 days + lifetime — or lifetime only.
3. Include `averageViewPercentage` per video (ADR 0016 excluded it as "a ratio"; per single video and window it is exact) — or leave it out.
4. Commits: two (Instagram O1+O2, YouTube O3+O4), all implemented and validated in one go, then one report.

## Scope fences

- Changes outside the usual frontend: Instagram provider/transport, sync planner + socialAssets gate, YouTube client allowlist + provider + new table (schema), v1 DTOs (additive only), lint-boundary allowlists, docs (ADR 0011/0016 addenda, providers/instagram.md, providers/youtube.md incl. its stale status lines, analytics.md, dashboard.md).
- No env changes, no prod Meta/Google calls by me, no change to ads analytics, messaging, auth or tenancy.

## Validation

unit/convex/tooling vitest, typecheck, lint, prettier, next build, revamp Playwright (new screenshots + axe), e2e (known dashboard-data:23), `git diff --check`, leak scan, local `convex dev` push.

## Your steps (I cannot do these)

1. Meta app → Facebook Login for Business → configuration 2144265229797946 → add `instagram_manage_insights`. Then reconnect Instagram on /connections after the deploy.
2. YouTube: connect the channel on /connections if it is not connected. To stop the weekly reconnect, publish the Google OAuth consent screen (Testing → In production).

## Deploy (on your word)

Convex prod first (dry run, then deploy), push main, Vercel + CI, smoke check. First real Instagram and YouTube syncs are checked on prod after your reconnects.
