# Colourful integration icons + Kinso-style inbox: plan

Local plan (not committed). Request (2026-11-07): "make the integrated app icons more colorful and
revamp the inbox UI, take inspiration from kinso.ai, make a plan and fix this frontend".
Workflow: plan → your approval → implement phase by phase → validate → report → commit → deploy
on your word. **No code is changed until you approve.**

## 1. What Kinso does (kinso.ai, looked at 2026-11-07)

- A narrow **rail of full-colour app logos** (Gmail, Instagram, LinkedIn, Slack, WhatsApp, Teams,
  Outlook) on the left of the inbox: each logo is a channel filter.
- **One-line rows**: photo avatar, name, relative time ("5m", "2d", "22 Mar"), one-line message
  preview, and the **channel's logo in colour at the right** of the row.
- A **search / ask bar** above the list; a morning briefing; AI-drafted replies; priority ranking.
- Soft surfaces: white panels on a faint warm-to-cool gradient, rounded window, thin hairlines,
  coloured logos as the only strong colour.

## 2. What we have today (prod 88b7fe1, your screenshots)

**Icons**

- Every icon is a grey Lucide outline. WhatsApp is a speech bubble and Instagram DMs a paper plane;
  Templates and Settings children reuse them; Connections cards use a megaphone, a play triangle and
  a camera for Google Ads / Meta Ads / YouTube / Instagram.
- Nothing in the app shows a real channel colour, so WhatsApp, Instagram, Google Ads, Meta and
  YouTube look alike at a glance (sidebar, rail, thread list badge, saved-reply tags, Connections,
  campaign rows "Google Ads · Active", organic platform switch, ⌘K results, phone dock).

**Inbox and conversation** (your WhatsApp conversation screenshot)

- **No workspace.** /inbox, /whatsapp and /instagram/messages are separate list pages; opening a
  conversation leaves the list. You go back and forth (Kinso keeps list and conversation side by
  side).
- **The conversation page wastes the screen.** The message area is a short box (one "Hello" and a
  large empty grey area), the page sits in a 1280 px column with wide empty margins, and the reply
  area and the details card float separately.
- **The closed reply window is said twice** (header line and reply area) and the way out, "Choose a
  template", is a small outline button.
- **The contact mark** is a grey circle with a 10 px channel glyph; the header reads like a form,
  not like a chat.
- **No day breaks** in the history ("Today", "3 Nov"), no relative times, no selected row in a list.
- Known defects in this area (logged in the revamp plan, not fixed, decision 9): D-M1 Enter in the
  saved-reply search / quick-reply field submits the form; D-M3 the WhatsApp composer shows when
  the number cannot send; D-M5 a typed draft is lost when the 30 s tick closes the window; D-M12
  "back" always goes to the channel page, even when you came from /inbox.

**What the data allows (no faking)**

- `v1/inbox:listThreads` gives per thread: channel, contact, account, last message time, customer's
  last message time, reply state, window end. **No message preview, no unread state, no search, no
  priority.** Kinso's preview line, unread dots, search bar, briefing and AI drafts need backend
  work first, so they are not in this plan (see decision 6).

## 3. Proposal

### A. Colourful integration logos (all screens)

- One component, `components/brand/channel-logo.tsx`: `<ChannelLogo channel="whatsapp" | "instagram"
| "google_ads" | "meta" | "youtube" size="sm|md|lg" />`. Full-colour marks as inline SVG:
  - WhatsApp green #25D366 glyph; Instagram glyph on its orange-pink-purple gradient; Google Ads
    tri-colour mark (blue #4285F4, yellow #FBBC04, green #34A853); Meta blue #0081FB infinity mark;
    YouTube red #FF0000 play tile.
  - Path data from Simple Icons (CC0) plus the brands' own colour rules, inlined (a few KB, no new
    dependency). Brand marks are used only to name the integration, as the brands' guidelines allow.
  - Decorative where the name is written next to them (`aria-hidden`), labelled where alone.
- Where they replace grey icons:
  - **Sidebar and rail:** WhatsApp, Instagram DMs, and the WhatsApp / Instagram children of
    Templates and Settings. Overview, Campaigns, etc. stay grey (not integrations), so the colour
    stays a signal and the sidebar does not turn into confetti.
  - **Phone dock and ⌘K page search** for the same pages.
  - **Connections** channel cards (Google Ads, Meta Ads, YouTube, Instagram), WhatsApp settings card.
  - **Inbox rows, conversation header and details**, saved-reply channel tags, template pages.
  - **Analytics:** the "Google Ads · Active" / "Meta · Active" platform line in campaign, breakdown
    and accounts tables, the KPI and spend-share platform names; organic Instagram / YouTube switch.
- The active sidebar item keeps its white pill; a coloured logo inside it reads as "this channel".

### B. The inbox as one workspace (Kinso layout, our data)

```
≥1280 px
┌────────────┬──────────────────────────┬──────────────────────────────────┬─────────────┐
│ app rail   │ Inbox · All              │ ● Meera Iyer   [WA] +1 555 …     │ Details     │
│ [All]      │ ───────────────────────  │  Reply window open · 21 h left   │ (toggle)    │
│ [WA logo]  │ (M) Meera Iyer     2m [WA]│ ──────────── Today ────────────  │ Name        │
│ [IG logo]  │     To +1 555… · open    │   ┌ Hello ┐                      │ Number      │
│            │ (V) @vikram…       1h [IG]│            ┌ Hi Meera … ┐ Read  │ Your number │
│ Saved      │     To @gudz… · unavail. │                                  │ Links       │
│ replies    │ …   Show more            │ [composer: text | saved | tmpl ▸]│             │
└────────────┴──────────────────────────┴──────────────────────────────────┴─────────────┘
```

- **Route group** `app/(dashboard)/(inbox)/layout.tsx` around /inbox, /whatsapp,
  /instagram/messages and both conversation routes: the rail and the thread list stay on screen
  while a conversation opens beside them. **URLs do not change** (deep links, notifications).
  Templates and settings pages stay outside.
- **App rail** (Kinso's logo rail): All, WhatsApp, Instagram as large coloured logos with names
  on hover / in the phone layout; Saved replies and templates below.
  - /inbox + `?channel=whatsapp|instagram` filters the unified list (new URL parameter, decision 3).
  - /whatsapp and /instagram/messages stay the channel lists (their own data source and labels).
- **Thread list**: the Phase 9 rows, restyled the Kinso way:
  - coloured initial avatar (a soft tint picked from the name, so people are told apart), name,
    **relative time** ("2m", "3h", "Yesterday", "3 Nov"), the channel logo in colour at the right;
  - second line: "To +1 555 …" and the reply-window tag (no preview: not in the API);
  - the open conversation's row is **selected** (`aria-current`), kept in view.
- **Empty pane** on /inbox with nothing open: "Choose a conversation" with the channel logos.

### C. The conversation pane

- **Header bar** (sticky): avatar, name, channel logo + number / handle, one reply-window chip that
  also counts down ("Open · 21 h left", "Templates only", "Replies unavailable"; from the existing
  window end, `useNow`), and buttons: Details (toggles the side panel), Templates, Saved replies.
- **History fills the height** between header and composer (no short box, no wide empty margins
  inside the workspace), with **day separators** ("Today", "Yesterday", "3 Nov 2026") from the
  message times, consecutive messages grouped, status ticks in words as now.
- **Composer pinned at the bottom**, as a card: text field, saved replies, quick replies (Instagram),
  templates, Send. When the window is closed: one clear card "The 24-hour reply window is closed.
  Send an approved template." with a primary "Choose a template" button (the header chip stops
  repeating it in a sentence).
- **Details** as a collapsible right panel (open by default ≥1536 px, toggle below, a sheet on
  phones): same facts and links as now.
- **Unchanged:** every send rule, limit, `clientMessageId`, role check, template rule, the pane keyed
  per conversation (no stale send), and every API call.

### D. Phones and tablets

- <1024 px: the rail becomes a row of logo chips above the list; list → conversation full screen
  with a back arrow; details in a bottom sheet.
- The back arrow returns to where you came from (/inbox vs the channel list): that is D-M12, see
  decision 4.

### E. Look and feel (from the redesign audit, applied only here)

- White panes on the existing canvas, hairlines, 14 px radii outside / 10 px inside; colour only from
  the logos, the brand blue for actions and the status tints.
- Hover and pressed states on rows and logo filters (200 ms, transform/opacity only), visible focus
  ring, `text-wrap: pretty` on message text, tabular numbers on times.
- No new UI or animation library.

## 4. Phases (each: implement → full validation → report → your commit word → deploy on your word)

| #   | Phase                       | Scope                                                                                                                              | Main files                                                                                                                                                      |
| --- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| K1  | Colourful integration logos | `ChannelLogo`; apply everywhere listed in 3A                                                                                       | `components/brand/channel-logo.tsx`, `nav.tsx`, `mobile-dock.tsx`, `command-palette.tsx`, `connections-view.tsx`, thread list, analytics tables, organic switch |
| K2  | Inbox workspace             | Route group layout, app rail, Kinso rows with relative time and selected state, empty pane, `?channel` (if approved)               | `app/(dashboard)/(inbox)/…`, `messaging/thread-list.tsx`, `inbox-view.tsx`, channel list views                                                                  |
| K3  | Conversation pane           | Header bar with countdown chip, full-height history with day breaks, pinned composer card, details toggle, D-M fixes (if approved) | `messaging/conversation.tsx`, both conversation views, both reply boxes, template pickers                                                                       |
| K4  | Phones, a11y, QA            | Phone list→pane flow, sheets, axe on every new state, screenshots at 375–1920, JS budget check, prod smoke                         | specs, as needed                                                                                                                                                |

Tests per phase: unit tests for every changed view (names, roles, send rules untouched), the revamp
screenshot suite with the made-up conversations (`tests/revamp/fixtures.ts`), axe snapshots, e2e.

## 5. Decisions needed

1. **Logos:** real brand marks in their colours (WhatsApp, Instagram, Google Ads, Meta, YouTube),
   inlined from Simple Icons (CC0), no new dependency? _(recommended)_ Or colourful generic icons in
   brand-coloured tiles (no trademarks)?
2. **Where colour goes:** integrations only (recommended), or tint every sidebar icon?
3. **Workspace + `?channel`:** the route-group workspace with a persistent list and the new
   `?channel=` parameter on /inbox (revamp decisions 4 and 5)? _(recommended)_
4. **Defects in this area:** fix D-M1 (Enter submits), D-M3 (WhatsApp composer when the number cannot
   send), D-M5 (draft lost when the window closes) and D-M12 (back to where you came from) inside K3?
   _(recommended: the new composer and back arrow would otherwise carry them forward)_
5. **Details panel default:** open on ≥1536 px and toggled below (recommended), or always toggled?
6. **Kinso features that need backend work** (not in this plan): last-message preview and unread
   state in `listThreads`, conversation search. Plan them as a separate backend change later?
7. **Delivery:** commit and deploy after each phase (K1 first, it is small and visible), or deploy
   once after K4?
