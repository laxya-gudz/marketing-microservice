# Gudz Marketing — demo video plan (planning only, nothing built yet)

Goal: one polished end-to-end demo video for YouTube and the resume. 1920x1080, 30 fps MP4,
spoken narration (text-to-speech), subtitles burned in **and** a separate `.srt` for YouTube captions.
Spoken name: "Goods" (written "Gudz" on screen and in subtitles).

## Found in the repo (2026-11-25)

- Local demo stack already exists: local Convex backend + `dev:auth` (dev JWT, no Clerk) + `dev:seed`
  (mock Meta Ads, Google Ads, Instagram, linked and synced) + `tests/revamp/fixtures.ts` /
  `socket.ts` (made-up WhatsApp + Instagram DM threads answered on the Convex socket; nothing written or sent).
- Current `dev-org` data looks messy on camera (reconnect warnings, "Multiple currencies", 82 days unsynced).
  Fix: a fresh demo org (`gudz-demo`) seeded with mock providers + FX rates (`convex/admin/fxRates.ts`) so totals convert to INR.
- Tools: Node 22, Python 3.13 (numpy, pillow), Playwright Chromium 1243. **No ffmpeg** (Playwright's bundled
  ffmpeg is VP8-only, cannot make MP4 or burn subtitles). Windows voices: David, Zira, Mark (US), Ravi, Heera (Indian English), all robotic.

## Pipeline

1. `demo/script.json` — scenes: narration text (with "Goods" phonetic), on-screen caption text, browser actions.
2. TTS per scene -> audio + word timings -> scene length follows the voice.
3. Playwright (Chromium 1920x1080) drives the local app; frames captured with the CDP screencast (sharp text,
   better than Playwright's 1 Mbps VP8 video). Injected soft cursor + click ripple + element highlight so viewers see where to look.
4. Title / architecture / closing cards rendered as HTML pages in the same browser (Gudz brand fonts and colours).
5. ffmpeg: frames + audio -> H.264/AAC MP4, subtitles burned in, light background music optional (none by default).
6. Outputs (git-ignored `out/demo-video/`): `gudz-marketing-demo.mp4`, `gudz-marketing-demo.srt`, `youtube-description.txt`
   (title, description with chapter timestamps, tags), `thumbnail.png`.

## Storyboard (~8 min)

| #   | Scene                                                                                                                          | Screen                                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| 1   | Intro: what Gudz Marketing is, who it is for                                                                                   | Title card                                                  |
| 2   | Architecture: Next.js 16 + React 19, Convex backend, Clerk multi-tenant orgs, provider adapters, sync engine, encrypted tokens | Diagram card                                                |
| 3   | Sign in (Gudz Control-style frame)                                                                                             | `/sign-in` (public prod page, signed out — no private data) |
| 4   | Connections: Meta Ads, Google Ads, Instagram, YouTube, WhatsApp                                                                | `/connections`                                              |
| 5   | Link ad accounts                                                                                                               | `/accounts` + popover                                       |
| 6   | Overview briefing: filters, compare, KPIs, chart, top campaigns                                                                | `/`                                                         |
| 7   | Campaign drill-down: campaign -> ad group                                                                                      | `/campaigns`, detail pages                                  |
| 8   | Breakdowns + conversions                                                                                                       | `/breakdowns`, `/conversions`                               |
| 9   | Organic: Instagram posts, YouTube channel + per-video page                                                                     | `/social`, video page                                       |
| 10  | Unified inbox: WhatsApp + Instagram DMs, 24-hour window, locked composer                                                       | `/inbox`, conversation                                      |
| 11  | Reply tools: saved replies, WhatsApp templates, Instagram templates builder, IG settings                                       | library pages                                               |
| 12  | Organization: INR / India time, roles (admin, editor, viewer)                                                                  | `/organization`                                             |
| 13  | ⌘K search + phone layout                                                                                                       | shell at 1440 and 375 px                                    |
| 14  | Engineering: 22 ADRs, Vitest + Playwright + axe, CI, Vercel + Convex prod                                                      | Card                                                        |
| 15  | Close: name, stack, links                                                                                                      | Card                                                        |

## Safety

- Only made-up data on screen (mock providers, fake names, 555-style numbers). No prod data, no tokens, no real ad ids.
- Local `PROVIDER_MODE` switched to `mock` for seeding, then restored to `live`.
- No app code changes. Pipeline lives in `demo/` (scripts) + `out/demo-video/` (ignored output). Commit only on your word.

## Decisions (asked in chat)

1. Voice engine. 2. ffmpeg download. 3. Data source. 4. Length.
