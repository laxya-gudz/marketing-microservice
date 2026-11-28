# Gudz Marketing (marketing-microservice): frontend revamp audit and plan

Planning only. No source file, branch, commit, deploy or environment variable was changed for this plan.

| Input                           | Where                                                                                        | Version inspected                                                                                      |
| ------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Target: the marketing app**   | this repo, `V:\marketing\marketing-microservice` → https://marketing-microservice.vercel.app | `main` @ `7f620bd` (2026-11-04)                                                                        |
| Gudz brand (source of truth)    | `laxya-gudz/gudz-landing` @ `redesign-2026`                                                  | `bcad27d`. Full extraction: the Gudz Control redesign plan (another repo, not included), Deliverable 2 |
| Reference product: Gudz Control | `laxya-gudz/delivery-erp` → `apps/control`; live at control-gudz.vercel.app                  | `main` @ `f3a22d6`; audited in code and live as Owner on 2026-11-04                                    |
| Reference UX: Kinso             | https://www.kinso.ai/                                                                        | Public site only (the app is behind a waitlist)                                                        |

How this plan was built:

- **Code audit:** every route, view, shared component, the shell, auth and tests. Two parallel read-only passes, with the key claims spot-checked by hand.
- **Live audit:** `/sign-in`, then a **signed-in read-only pass as admin** on 2026-11-04 (section 1.8). It covered every route at 1440 px, the shell at 1024 and 375 px, startup and navigation timing, and a focus and heading check. The organization had no ad accounts, no Instagram and no WhatsApp linked (YouTube only), so the inbox with real threads was audited from code.

---

## 0. What the references give this app

| Reference                          | What to take                                                                                                                                                                                                                                                                                                                                                                                                                      | What not to take                                                                                                  |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Gudz landing (`redesign-2026`)** | Exact brand: Instrument Sans + JetBrains Mono, the `#27AAE1` / `#0B7BB0` palette, ink neutrals, hairlines and two soft shadows, tactile buttons, the 18 px dot grid, the logo, the favicon, and the copy rules. Its `app/globals.css:89-129` already maps **shadcn's CSS variables** onto the Gudz palette. This app is shadcn on Next.js, so that mapping is almost drop-in.                                                     | The marketing-site layouts, three.js scenes and the hero.                                                         |
| **Gudz Control**                   | How the Gudz brand looks applied to a **product**: dense lists, record pages with a context column, the boot splash (wordmark plus bar), `ReasonDialog` / `ConfirmDialog` / `SecretReveal` patterns, the ⌘K palette, the phone dock, the explainer callouts, and the empty-state style. Its weak spots are already logged (focus ring, contrast, top-nav overflow at 1024 px, uppercase badge), so this app should not copy them. | Tabler icons, TanStack Router and Control's code (different stack).                                               |
| **Kinso**                          | One inbox for every channel, a channel rail, ranked or filtered threads, a conversation pane, a context panel, an always-visible search, and a briefing-style overview. **This app is a much closer fit than Control:** it already has a unified `/inbox` over WhatsApp and Instagram, saved replies, templates, quick replies and connections.                                                                                   | Gradients, glass, AI drafting, cross-channel "connected conversations" (no API for them), unread counts (no API). |

The product name in the UI should be **"Gudz Marketing"**: that's the landing name (`content/en/products/marketing.ts:5`). The app currently says "Marketing" in the header and "Marketing Microservice" in titles (decision 1).

Landing promises not built here (real-revenue ROAS, AI content studio, calendar and publishing, competitor watch, weekly briefs, GA4, LinkedIn, X) are out of scope. The new nav must not suggest they exist.

---

## Deliverable 1: existing application audit

### 1.1 Architecture

| Area                          | Implementation                                                                                                                                                                                                                                                                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Framework                     | Next.js **16.3.6** App Router (`proxy.ts` instead of middleware), React 19.2.8 with the React Compiler (`babel-plugin-react-compiler`), TypeScript, Tailwind v4 (`@tailwindcss/postcss`), `tw-animate-css`                                                                                                                     |
| Routes                        | Thin server `page.tsx` files set `metadata.title` and render a `"use client"` view from `components/dashboard/views/*`                                                                                                                                                                                                         |
| Data                          | Convex reactive queries (`convex/react`, `useQuery` / `usePaginatedQuery`) over the public `convex/v1` API. `useAnalyticsQuery` keeps the previous result while args load (`isUpdating`). Data regions sit inside `QueryBoundary` (Next `catchError`), keyed by the query args. No other client cache.                         |
| Auth and tenancy              | **Clerk 7.9** organizations (SaaS; personal accounts off). `useClerkConvexAuth` requests the `convex` JWT for the **active organization**. `proxy.ts` sends visitors to sign-in or to choose an organization; Convex verifies every call. Dev-token mode is for local builds and tests only.                                   |
| Org gate                      | `AppShell` → `OrgGate`: Convex auth, then `v1.orgs.ensure` (again after every Clerk org switch), then `v1.orgs.me`. The org must match Clerk's active org (300 ms retry, up to 20 attempts). Children mount only when ready and remount on an org switch. `OrgProvider` supplies name, role, reporting currency and time zone. |
| Roles (org)                   | **viewer**: read only. **editor**: can reply, edit saved replies and Instagram templates. **admin**: also connections, WhatsApp templates and connect flows, Instagram ice breakers, DM settings, Clerk organization profile.                                                                                                  |
| Shell                         | `components/dashboard/app-shell.tsx`: skip link; sticky 56 px header (mobile Sheet trigger, brand, `OrgBadge`, `ConvexStatus`, Clerk `OrganizationSwitcher` + `UserButton`); a non-sticky `w-56` sidebar from `lg:`; content capped at `max-w-7xl`.                                                                            |
| Navigation                    | `nav.tsx:22-40`: **11 flat items**: Overview, Campaigns, Breakdowns, Conversions, Accounts, Organic, Organization, Inbox, WhatsApp, Instagram DMs, Connections. Lucide icons. Every link carries the analytics filter params, even to Inbox, Organization and Connections.                                                     |
| URL contracts                 | Global: `preset, from, to, compare, cfrom, cto, platforms, accounts, granularity`. Per page: `sort, dir, tab, level, primaryOnly, window, actionType, platform, account, pdir`. Updated with `router.replace({scroll:false})`. OAuth callback params on `/connections`.                                                        |
| Styling                       | Stock shadcn **new-york / neutral**. `oklch` grayscale tokens, Geist fonts, `--radius` 0.625rem. Dark tokens exist, but nothing sets `.dark`, so the 29 `dark:` variants are dead. Hard-coded amber, emerald and red in notices, delta chips and value text.                                                                   |
| Primitives                    | `components/ui`: badge, button, card, chart, checkbox, dropdown-menu, input, label, popover, select, separator, sheet, skeleton, table, tabs, toggle, toggle-group, tooltip. **Missing:** Dialog, Textarea, Command (palette), Avatar. Native `<select>`, radio and checkbox inputs are used beside the Radix ones.            |
| Icons                         | `lucide-react`: 32 icons in 30 files. The brand bans Lucide on the website (decision 2).                                                                                                                                                                                                                                       |
| Charts                        | Recharts 3.8 through `components/ui/chart.tsx`. `--chart-1` is light grey on white, and there's no Y-axis formatter.                                                                                                                                                                                                           |
| Tests                         | Vitest unit tests (components, lib, convex, tooling). Playwright `tests/e2e`: shell, org status, accessibility, smoke and social run without a backend; data journeys need the local Convex backend plus `dev:seed`. Separate configs for the connections and Meta journeys. **No screenshot baselines.**                      |
| Performance (live `/sign-in`) | 31 JS files, **240 KB gzip** first-party JS, CSS 14 KB, Geist only. DOMContentLoaded 601 ms, load 2.6 s, **LCP 3.3 s**, waiting on Clerk's widget.                                                                                                                                                                             |

### 1.2 Route inventory (25 routes)

The **Proposed** column refers to the layouts in 4.3.

#### Analytics (paid)

| Route                          | Today                                                                                                                  | Data (`api.v1.*`)                                                                                                           | Who | Problems                                                                                                                                                  | Proposed                                                                                                                                                                        |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/` Overview                   | Paid KPIs vs comparison, trend chart, spend split by platform, top 5 campaigns, reauth banner, coverage and FX notices | `analytics.overview`, `timeSeries`, `breakdown{platform}`, `performance{campaign,5}`, `connections.list`, `adAccounts.list` | all | KPI grid before anything else; the empty state has no link to Connections; platform split and top campaigns have no updating state; light-grey chart line | L1 briefing: attention strip (reconnect needed, coverage gaps, FX notes), KPI strip, trend, spend split, top campaigns, and a messaging summary from existing data (decision 8) |
| `/campaigns`                   | Sortable campaign table (sort and dir in the URL; rows per page and cursor in local state), sticky name column         | `analytics.performance{level:campaign}`                                                                                     | all | A sort click remounts the table and resets rows per page (D-A2); sticky cell background ignores row hover                                                 | L2 data workspace: toolbar (filters, sort, density), table, pagination                                                                                                          |
| `/campaigns/[id]`              | Header facts, KPIs, chart, tabs (ad groups, ads, conversions in `?tab`)                                                | `overview{entity}`, `timeSeries{entity}`, `performance{parent}`, `actions{entity}`                                          | all | Tabs styled by shadcn defaults; the breadcrumb is bare                                                                                                    | L3 record: identity bar, KPI strip, chart, tabs, context panel (account, platform, status, freshness)                                                                           |
| `/campaigns/[c]/ad-groups/[a]` | Same, with parent validation                                                                                           | same, plus a second `overview` just for the breadcrumb name                                                                 | all | An extra full query for one name                                                                                                                          | L3; reuse the campaign name if the API already returns it (no API change)                                                                                                       |
| `/breakdowns`                  | `tab` = platform / account / placement, plus `level` for placement; SpendShare and a table                             | `analytics.breakdown`, `adAccounts.list`                                                                                    | all | No sticky column, unlike the other tables                                                                                                                 | L2                                                                                                                                                                              |
| `/conversions`                 | `level`, `primaryOnly` (sent to the API), plus `window` and `actionType` (client-side filters)                         | `analytics.actions`                                                                                                         | all | Rowgroup headers are dense with no hierarchy                                                                                                              | L2 with grouped rows                                                                                                                                                            |
| `/accounts`                    | Ad accounts with sync coverage and 4 KPI columns; "Manage in Connections"                                              | `adAccounts.list`, `connections.list`, `breakdown{account}`                                                                 | all | Shows "—" and "Never" before data arrives (D-A7)                                                                                                          | L2 directory: status tags, freshness, links to Connections                                                                                                                      |

#### Organic

| Route                | Today                                                                                                                                                    | Data                                                                               | Who | Problems                                                                                                                      | Proposed                                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `/social`            | `platform=youtube` switch. **Instagram**: account picker, KPIs, series, posts table (UTC day basis). **YouTube**: channel days and videos (Pacific time) | `socialAccounts.*`, `organicAnalytics.*`, `socialPosts.list`, `youtubeAnalytics.*` | all | Near-duplicate chart component; stale "managed outside this dashboard" copy; links to Instagram all share one accessible name | L2 with a segmented platform switch, KPI strip, chart, media table with thumbnails where the DTO has them |
| `/social/posts/[id]` | Lifetime KPIs and snapshots chart                                                                                                                        | `socialPosts.get`                                                                  | all | The not-found page links to Campaigns (D-A6)                                                                                  | L3 record                                                                                                 |

#### Messaging (the Kinso core)

| Route                                    | Today                                                                                                                                                      | Data                                                                                                  | Who                     | Problems                                                                                                                                                   | Proposed                                                                                  |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `/inbox`                                 | Read-only thread list across WhatsApp and Instagram; channel ToggleGroup (local state); "Show more"; each row links to the channel conversation page       | `inbox.listThreads` (paginated, 25 per page)                                                          | all                     | Wrapping rows; no selected state; channel filter not in the URL; can show a false empty state (D-M2)                                                       | **L4 inbox workspace**: channel rail, thread list, conversation pane, context panel (4.4) |
| `/inbox/saved-replies`                   | List and editor: title, channel checkboxes, text counter, name placeholder, quick-reply chips (Instagram), starter gallery, delete                         | `savedReplies.*`                                                                                      | editors and admins edit | Notice-at-top pattern repeated; native checkboxes; Enter saves the form from the chip field (D-M1)                                                         | L6 library: list plus side sheet editor                                                   |
| `/whatsapp`                              | WhatsApp conversation list ("Reply window open" or "Templates only")                                                                                       | `whatsapp.listConversations`                                                                          | all                     | A copy of the `/inbox` list; one bad row breaks the whole page (D-M4)                                                                                      | Same L4 workspace with WhatsApp preselected; route kept                                   |
| `/whatsapp/conversations/[id]`           | Reply window, bubbles (status, template, coexistence origin), "Show older", ReplyBox (window open only) plus TemplatePicker, for editors and admins        | `whatsapp.getConversation`, `listMessages`, `sendText`, `listTemplates`, `sendTemplate`               | reply: editor+          | Composer not sticky, no auto-scroll, draft lost when the window closes (D-M5), no "unavailable" state (D-M3), back link always goes to `/whatsapp` (D-M12) | Conversation pane inside L4; sticky composer; context panel                               |
| `/whatsapp/settings`                     | Embedded signup (new number or coexistence), accounts, retry, connect again, disconnect                                                                    | `whatsapp.getSignupConfig`, `signup.*`, `listAccounts`, `retrySetup`, `disconnectAccount`             | admin                   | Unavailable and SDK-blocked notices are well built; visual style is generic                                                                                | L6 settings: channel card, numbers list, actions                                          |
| `/whatsapp/templates`                    | Account select, status filter with counts, cards (rejection text), builder with starters and preview, submit for review, delete (30-day name lock)         | `listAccountTemplates` (action, not reactive), `createTemplate`, `deleteTemplate`                     | admin                   | Enter submits the template for review from "Add a variable" (D-M1); different UX from Instagram templates                                                  | L6 library: list, builder in a full-height sheet with a sticky preview                    |
| `/instagram/messages`                    | Instagram DM list ("Replies unavailable" / open / closed)                                                                                                  | `instagramMessaging.listConversations`                                                                | all                     | A copy of the list                                                                                                                                         | L4 with Instagram preselected                                                             |
| `/instagram/messages/conversations/[id]` | Reply modes (blocked, not opened, 24 h, human agent), bubbles with template previews and quick replies, ReplyBox (byte counter, 13 chips), template picker | `instagramMessaging.*`, `instagramTemplates.list`, `sendTemplate`                                     | reply: editor+          | Same pane problems as WhatsApp; retry loop (D-M9); silent template send (D-M11)                                                                            | Conversation pane inside L4                                                               |
| `/instagram/messages/settings`           | Per-account availability: enable, disable (30-day purge), retry; ice breakers (4 × 80)                                                                     | `socialAccounts.list`, `instagramMessaging.listAccounts`, `getAvailability` per row, `setIceBreakers` | admin edits             | First 100 accounts only (D-M10)                                                                                                                            | L6 settings                                                                               |
| `/instagram/messages/templates`          | In-app templates (buttons or cards) with builder and preview                                                                                               | `instagramTemplates.*`                                                                                | editor+                 | Delete can fire twice (D-M8)                                                                                                                               | L6 library (same pattern as WhatsApp templates)                                           |

#### Setup, account, auth, system

| Route                                    | Today                                                                                                                                                                                      | Data                                                                                                                                                                 | Who                     | Problems                                                                                                                                                     | Proposed                                                                                                                             |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `/connections`                           | Google Ads, Meta, YouTube and Instagram sections: connect (OAuth in the same tab), callback result handling, discovered accounts (radio table), link, refresh, disconnect (inline confirm) | `connections.*` (`beginConnect`, `completeConnect`, `linkAdAccounts`, `refreshAssets`, `linkSocialAccounts`, `disconnect`), `adAccounts.list`, `socialAccounts.list` | admin acts; others view | Native selects; no Instagram multi-connection picker; banner misses YouTube and Instagram (D-A8)                                                             | L6 "Channels" page: one card per channel with status, accounts and actions. **Path `/connections` must not move** (OAuth allowlist). |
| `/organization/[[...]]`                  | Clerk `OrganizationProfile` (members, invitations, roles) inside the shell                                                                                                                 | Clerk                                                                                                                                                                | admin                   | Clerk default look                                                                                                                                           | Same component, themed with Clerk `appearance`                                                                                       |
| `/sign-in`, `/sign-up`                   | Clerk `SignIn` / `SignUp` in `AuthPageShell`                                                                                                                                               | Clerk                                                                                                                                                                | public                  | **Signed-out visitors never see it**: the proxy sends them to Clerk's hosted page (D-A10). Default Clerk look; "Development mode" badge (DEV Clerk instance) | L7 auth: Gudz split frame (like Control) plus Clerk `appearance`                                                                     |
| `/session-tasks/choose-organization`     | Clerk `TaskChooseOrganization`                                                                                                                                                             | Clerk                                                                                                                                                                | signed in, no org       | Default look                                                                                                                                                 | L7                                                                                                                                   |
| `/privacy`, `/data-deletion`             | Static legal pages                                                                                                                                                                         | —                                                                                                                                                                    | public                  | Plain                                                                                                                                                        | Brand typography only                                                                                                                |
| `loading.tsx`, `error.tsx`, not-found ×2 | Skeletons with `role=status`; `describeError` with retry; EmptyState not-found                                                                                                             | —                                                                                                                                                                    | —                       | No root error boundary (D-A4); not-found always links to Campaigns                                                                                           | L8 system pages; Gudz loader                                                                                                         |

### 1.3 Production-critical behaviour (must not change)

1. **Org gate:** order (ensure → me), active-org match, children mount only when ready and remount on switch, tenant from the token only, `hidePersonal`, switcher lands on `/`.
2. **OAuth on `/connections`:**
   - The return URL is `${origin}/connections?…&connect=<provider>`, and that path is allowlisted on the server.
   - The callback is parsed once, the params are stripped with `replace`, and `completeConnect` runs exactly once, after the gate is ready.
   - The consent page opens in the same tab. In-flight guards stop double connects.
3. **WhatsApp embedded signup:** `start()` runs directly in the click; one attempt at a time; the code is never rendered or stored; only admins load the SDK.
4. **Sending:**
   - `clientMessageId` is set per draft, renewed on edit, and kept across retries. In-flight guards. No automatic resend; "unknown" status warns before any resend.
   - The server decides window and eligibility. The client only gates the UI (30 s tick, never upgrades).
   - Instagram `accountId` must equal `conversation.messagingAccountId`.
   - Limits: WhatsApp 4096 characters, Instagram 1000 UTF-8 bytes, 13 quick replies.
   - WhatsApp sends approved templates only, with every variable filled.
   - The human-agent window shows only when the DTO field is present.
5. **Stale-pane safety:** a conversation pane keeps the previous result while args change. In a persistent pane it must be keyed by `conversationId`, or it could show (or send to) the previous conversation.
6. **URL contracts:**
   - Filter parsing falls back to defaults; drill-down links carry only the global filter params.
   - `notFoundAsPage` on entity and post routes; parent validation.
   - Error copy comes only from the error contract (`errors.ts`).
7. **Roles:** every editor and admin check moves with its control, unchanged.
8. **Clerk wiring:** `ClerkProvider` mounts only with a valid key; dev-token builds never load Clerk.

### 1.4 Functional defects found (separate from the redesign; logged, not fixed)

| #     | Defect                                                                                                                                                                                                                                                                              | Where                                                                                                                                                                  |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D-A1  | `QueryBoundary` remounts its subtree whenever the query args change. `useAnalyticsQuery`'s kept-previous-data ("Updating…") is lost on every filter change, and skeletons flash instead. Verified.                                                                                  | `components/dashboard/query-boundary.tsx:86` and every view's `resetKey`                                                                                               |
| D-A2  | Campaign and entity tables: a sort click remounts the table, resetting rows per page to 25 and showing skeletons                                                                                                                                                                    | `views/campaigns-view.tsx:13-18`, `entity-detail.tsx:109`                                                                                                              |
| D-A3  | Org-switch retry budget (`attempt`) is never reset. After 20 mismatches in one session, a later switch fails at once, with no retry button.                                                                                                                                         | `org-gate.tsx:50`                                                                                                                                                      |
| D-A4  | No root `app/error.tsx` or `global-error.tsx`. Errors in the gate's `orgs.me` or in `ConvexStatus` crash to Next's default page.                                                                                                                                                    | `app/`                                                                                                                                                                 |
| D-A5  | `adAccounts.list` (FilterBar), `connections.list` (ReauthBanner) and `socialAccounts.list` sit outside any `QueryBoundary`, so one failure takes the whole page                                                                                                                     | filter-bar, notices, organic and YouTube views                                                                                                                         |
| D-A6  | Missing social post: the not-found page says "Back to campaigns"                                                                                                                                                                                                                    | `(dashboard)/not-found.tsx:14`                                                                                                                                         |
| D-A7  | Accounts page shows "—" and "Never" before the breakdown loads, with no loading state                                                                                                                                                                                               | `accounts-view.tsx:125-135`                                                                                                                                            |
| D-A8  | ReauthBanner offers reconnect only for Google Ads, Meta and WhatsApp, not YouTube or Instagram; the YouTube view never shows it                                                                                                                                                     | `notices.tsx:132-149`                                                                                                                                                  |
| D-A9  | Stale copy: Instagram "managed outside this dashboard"; auth error "Open the dashboard from your app again" (wrong in SaaS mode)                                                                                                                                                    | `organic-view.tsx:104`, `errors.ts:76-79`                                                                                                                              |
| D-A10 | **Signed-out redirect leaves the app.** `redirectToSignIn()` is called without the app's sign-in URL, so visitors go to Clerk's hosted page (`golden-grizzly-9293.accounts.dev`) instead of `/sign-in`. Confirmed live.                                                             | `proxy.ts:26`                                                                                                                                                          |
| D-A11 | **Phone header overflow (live).** At 375 px the header is 712 px wide, so every page scrolls sideways and the org switcher and user menu are off-screen. The new shell (Phase 4) removes the cause.                                                                                 | `components/dashboard/app-shell.tsx:38-60`                                                                                                                             |
| D-M1  | **Enter submits the wrong form.** Search, chip-label and "add variable" inputs sit inside the reply, saved-reply and template-builder `<form>`s. Enter sends the reply, saves the saved reply, or **submits the WhatsApp template to Meta for review**. Verified for the reply box. | `instagram/reply-box.tsx:95,168`, `messaging/saved-reply-picker.tsx:75`, `instagram/template-picker.tsx:124`, `saved-replies-view.tsx:228`, `template-builder.tsx:381` |
| D-M2  | `/inbox` shows "No conversations yet" when the server skipped every row on page 1 but more pages exist (no "Show more")                                                                                                                                                             | `inbox-view.tsx:71`, `convex/v1/inbox.ts:146-149`                                                                                                                      |
| D-M3  | WhatsApp conversation shows the composer even when the number can't send; it's refused only after Send (`/inbox` marks it unavailable)                                                                                                                                              | `whatsapp-conversation-view.tsx:145`                                                                                                                                   |
| D-M4  | One conversation with a missing number makes `listConversations` throw INTERNAL, so the whole `/whatsapp` page errors                                                                                                                                                               | `convex/v1/whatsapp.ts:180,199`                                                                                                                                        |
| D-M5  | The typed draft is lost when the 30 s tick closes the reply window (ReplyBox unmounts)                                                                                                                                                                                              | both conversation views                                                                                                                                                |
| D-M6  | Instagram composer copy with the deployment flag off contradicts settings                                                                                                                                                                                                           | `lib/instagram/messages.ts:160`                                                                                                                                        |
| D-M7  | Inconsistent labels: `/inbox` says "Reply window closed" where `/whatsapp` says "Templates only"; neither list shows the human-agent window                                                                                                                                         | `lib/inbox/threads.ts:38`                                                                                                                                              |
| D-M8  | Instagram template and saved-reply deletes have no in-flight guard (a double click gives a NOT_FOUND notice); the failure title says "not saved"                                                                                                                                    | `instagram-templates-view.tsx:74`, `saved-replies-view.tsx:297`                                                                                                        |
| D-M9  | Instagram `client_message_id_reused` doesn't renew the draft id, so Send keeps failing until the text is edited                                                                                                                                                                     | `instagram/reply-box.tsx:86`                                                                                                                                           |
| D-M10 | Instagram DM settings reads only the first 100 social accounts, with no pagination                                                                                                                                                                                                  | `messaging-accounts.tsx:29,471`                                                                                                                                        |
| D-M11 | A successful Instagram template send gives no confirmation                                                                                                                                                                                                                          | `instagram/template-picker.tsx:81`                                                                                                                                     |
| D-M12 | Conversation back links always go to the channel page, even when you came from `/inbox`                                                                                                                                                                                             | both conversation views                                                                                                                                                |

D-A1, D-A2 and D-M1 directly affect the revamp's loading and composer design. Fixing them first is recommended (decision 9).

### 1.5 UI problems (presentation)

- **No Gudz identity:** grey primary, Geist, a BarChart3 icon plus "Marketing", the default favicon, "Marketing Microservice" titles.
- **Flat navigation:** 11 items in one list; Organization sits between Organic and Inbox; three messaging entries; Connections last.
- **Developer chrome in production:** the "Convex: {service}" badge; raw lowercase role badge; destructive error-code badge in the header.
- **Header overflow:** at 375 px the header likely overflows (org name, 2 badges, Clerk switcher, avatar), but this isn't confirmed live yet. The sidebar isn't sticky.
- **Duplication (messaging):**
  - Three thread lists, two of each of these: thread, bubble, reply window, composer and template preview.
  - Two template pickers with different UX.
  - Three starter galleries, four confirm patterns, five copies of the notice-at-top block, and a `FIELD` class repeated in four files.
  - Native inputs mixed with Radix ones.
- **Colour hard-coding:** amber, emerald and red in notices, delta chips, value text and the organic notice; dead `dark:` variants.
- **Charts:** light-grey `--chart-1` line on white; unformatted Y axis; near-duplicate chart components.
- **Accessibility:**
  - EmptyState titles are `<p>`, not headings.
  - Repeated "View on Instagram" link names.
  - No live region for incoming messages.
  - Confirm patterns without Escape or focus return.
  - Default shadcn ring (`oklch(0.708 0 0)` at 50 %) is faint.
- **Responsive:** every table relies on horizontal scroll; no list-detail on mobile for conversations.

### 1.6 What a unified inbox needs, and what exists

- **Exists:**
  - `inbox.listThreads` (paginated, both channels).
  - Both channels' `getConversation`, `listMessages` and send APIs.
  - Saved replies.
  - Both template systems.
  - Account lists, availability and the reply-window helpers.
- **Missing (no API, so no UI for them):**
  - last-message preview, unread or read state, assignment
  - conversation search, per-account filter on `listThreads`
  - media display or sending (attachments show "(not shown in this inbox)")
  - Messenger (planned, ADR 0018 M1–M6)
- The revamp **must not fake these**. They are listed as backend follow-ups (decision 12).

### 1.7 Existing tests to keep green

- `npm run check`: typecheck, lint, format check, then Vitest (unit, convex, tooling).
- `npm run test:e2e`: shell, accessibility and smoke without a backend; data journeys locally.
- The connections and Meta journeys (their own config).
- Component tests under `components/dashboard/**/*.test.tsx` assert text and roles, so restyling must keep the accessible names or update the tests in the same change.

### 1.8 Live signed-in audit (2026-11-04, admin, read only)

Signed in as **admin** of "VISHESH's Organization", reporting in USD. This is the account's only organization. I opened every route at 1440 px, and Overview and Channels at 1024 and 375 px. Nothing was sent, connected, edited or switched.

**Data in this organization:**

- **No ad accounts linked**, so every analytics page shows empty states.
- **No Instagram** (organic or DMs) and **no WhatsApp number**, so Inbox, WhatsApp and Instagram DMs are empty, and saved replies has none.
- **YouTube is connected** and syncing (channel days through 1 Nov).
- **What I couldn't see:** the inbox and conversation screens with real threads. They come from the code audit. A seeded or second organization is needed to check them visually (Phase 1).

**Confirmed or new findings:**

1. **Startup is slow (new, performance).** A warm-cache reload of `/` shows the gate skeleton at 0.6 s and **content at 4.5 s** (LCP 4.7 s). Timeline:
   - Clerk's first session-token request starts at **2.0 s**.
   - A second runs one after the other at **2.9 s** (about 0.4 s each).
   - Then Convex auth, `orgs.ensure` and `orgs.me`, then the page queries.
   - It loads 34 JS files, 2.1 MB decoded.
   - Every hard load or deep link pays this. In-app navigation takes **0.6 to 1.0 s** per route, a skeleton flash each time with no route-progress indicator.
   - **Plan impact:** Phase 5 adds `preconnect` hints for the Clerk and Convex origins, shows the shell immediately with a branded gate loader, and investigates why the token is fetched twice, as a frontend-only check in `lib/auth/use-clerk-convex-auth.ts`.
2. **Phone header overflows (new defect, D-A11).** At 375 px the header is **712 px wide**: brand, org name, role chip, currency chip, the Clerk switcher and the avatar. Every page scrolls sideways, and the org switcher and user menu are off-screen (x≈676). 1024 px is fine.
3. **Header noise (confirmed).** The org name appears twice (`OrgBadge` and the Clerk switcher), next to raw "admin" and "USD" chips and the black "Convex: marketing-microservice" developer badge.
4. **Empty-state stacking (new UX finding).**
   - With nothing linked, Overview shows **four separate empty states** (KPIs, chart, platforms, top campaigns). None links to Channels.
   - Channels shows **two empty blocks per provider** that isn't connected ("not connected" plus "No … account linked yet").
   - **Plan impact:** one page-level "Connect your first channel" state per route, linking to the right Channels card.
5. **Stale copy (D-A9, confirmed, with one more case).** Organic says "Connections are managed outside this dashboard", and Instagram DM settings says "linked through your integration". Both are wrong, because Channels is in the nav.
6. **Filter bar on phones.** At 375 px the five stacked filter controls fill the whole first screen of Overview. **Plan impact:** on phones, collapse to one "Last 30 days · All accounts" summary that opens a sheet.
7. **Organization page.** Clerk's `OrganizationProfile` renders as a floating card with its own inner nav, a purple default avatar and a "Development mode" footer (DEV Clerk instance). It looks nothing like the app. **Plan impact:** Clerk `appearance` theming, and render it full width as a settings page.
8. **YouTube table.** A long daily table: many "—" cells, Unknown and Not reported chips, a partial-data notice, and a scroll area nested inside the page. **Plan impact:** a summary strip and chart above the table, compact status, and no nested scroll.
9. **Focus visibility (confirmed).** Sidebar links get a 1 px grey outline at 50 % opacity (shadcn `outline-ring/50`), about 1.5:1 on white. The Clerk user-menu button shows **no** focus indicator. **Plan impact:** a 2 px `#0B7BB0` focus ring in the tokens, plus Clerk `appearance` focus styles.
10. **What works.** Skip link present; heading outline correct on Channels; no unnamed buttons; `aria-current` on nav; titles change per route (format "Page · Marketing Microservice"). Content stayed mounted for 2 minutes of idle (no gate re-run on token refresh).
11. **Signed-out redirect (D-A10, confirmed).** Visitors without a session land on Clerk's hosted `golden-grizzly-9293.accounts.dev` page, not `/sign-in`.

Defect D-A11 is added to 1.4.

---

## Deliverable 2: Gudz branding for this app

All values and source paths are in the Control plan, Deliverable 2. Because this app is **also Next.js with shadcn**, most of the brand can be adopted almost verbatim:

| Brand item             | Landing source                                                                                                                                                      | How it lands here                                                                                                                                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fonts                  | `app/[locale]/layout.tsx:13-14`: `Instrument_Sans` and `JetBrains_Mono` from `next/font/google`, `display: "swap"`                                                  | Same calls in `app/layout.tsx`, replacing Geist. Same variables (`--font-instrument`, `--font-jetbrains`), mapped to `--font-sans` and `--font-mono`.                                                                       |
| shadcn tokens          | `app/globals.css:89-129` (primary `#0B7BB0`, ring `#27AAE1`, border `#E7E9ED`, input `#D6DAE0`, accent `#EEF8FD`, destructive `#D14343`, sidebar tokens, chart-1…5) | Replace this app's `:root` values (`app/globals.css:50-83`). Drop the dead `.dark` block (decision 10).                                                                                                                     |
| Gudz palette           | `app/globals.css:32-46` (paper, canvas, ink, muted, faint, line, blue scale, amber)                                                                                 | Add it as `@theme` colours next to the shadcn variables. Add the status tones Control uses (ok, ok-tint, danger-tint, amber-tint) for status only.                                                                          |
| Shadows, radii, motion | `:48-49`, `:22`, `:91-96`, `lib/motion.ts`                                                                                                                          | As tokens. Include the reduced-motion block (`:292-303`).                                                                                                                                                                   |
| Buttons                | `:305-416` `.btn-primary` / `.btn-secondary` / `.btn-quiet` / `.btn-arrow`                                                                                          | Applied through the shadcn `Button` variants (`components/ui/button.tsx`)                                                                                                                                                   |
| Logo                   | `components/logo.tsx` (inline SVG, `currentColor`)                                                                                                                  | Copied as `components/brand/logo.tsx` (same framework, no changes)                                                                                                                                                          |
| Favicon                | `app/favicon.ico`                                                                                                                                                   | Replaces `app/favicon.ico`, using the same Next.js app-dir convention                                                                                                                                                       |
| Glyphs                 | `components/site/glyphs.tsx` (50 glyphs, 1.5 px stroke, one blue detail)                                                                                            | Ported for nav, channel and empty-state identity (decision 2)                                                                                                                                                               |
| Dot grid               | `components/site/living-dots.tsx:32` (CSS layer only)                                                                                                               | Auth panel, empty states, system pages                                                                                                                                                                                      |
| Loader                 | **None in the landing.** Control's `BootSplash` (wordmark plus 3 px bar) is the established Gudz product loader.                                                    | Org-gate first load (4.6)                                                                                                                                                                                                   |
| Product framing        | Landing mockups `components/products/visuals/marketing.tsx`: a `Window` with a breadcrumb path ("Marketing / Attribution")                                          | Top-bar breadcrumb pattern                                                                                                                                                                                                  |
| Clerk screens          | —                                                                                                                                                                   | Clerk `appearance` (`variables`: colorPrimary `#0B7BB0`, colorText `#0F1115`, fontFamily Instrument Sans, borderRadius `10px`; `elements` for buttons and inputs) so sign-in, org switcher, user menu and org profile match |
| Copy                   | `docs/SITE_GUIDE.md` (sentence case, no exclamation marks, no all caps, plain words)                                                                                | Applied when restyling. Wording changes are listed per phase, not silent.                                                                                                                                                   |

Light theme only, same as the brand and Control.

---

## Deliverable 3: Kinso patterns mapped to this app

| Kinso pattern                       | Gudz Marketing equivalent                                                                                                                                                                                               | Route                                                                    |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Integration rail of message sources | **Channel rail** inside the inbox: All, WhatsApp, Instagram (Messenger later). Each entry shows the connected-account state from `whatsapp.listAccounts` / `instagramMessaging.listAccounts` and links to its settings. | `/inbox` and the conversation routes                                     |
| Inbox list                          | `inbox.listThreads` rows: contact, channel glyph, account, reply-state tag (open, templates only, human agent, unavailable), relative time. Selected row lifted like Kinso's. **No previews or unread** (no API).       | same                                                                     |
| Conversation                        | The existing conversation views, with the composer pinned to the bottom, bubbles grouped by day, delivery status, and "Show older" at the top                                                                           | `/whatsapp/conversations/[id]`, `/instagram/messages/conversations/[id]` |
| Draft and suggestion                | The existing **saved replies, templates and quick replies**, surfaced as a composer toolbar plus a side-panel tab. No AI drafting.                                                                                      | composer                                                                 |
| Contextual panel                    | Contact and channel facts, reply window with countdown, account, template shortcuts, saved replies, settings links                                                                                                      | context panel                                                            |
| Ask / search bar                    | A **⌘K palette**: jump to any page, recent conversations and records viewed in this browser, actions (new saved reply, new template, connect a channel, change date range). No server search (decision 6).              | global                                                                   |
| Morning briefing                    | **Overview** opens with "needs attention" from existing data: connections needing reauth, coverage and FX notices, reply windows closing soon (from `listThreads` reply state), then KPIs and trends                    | `/`                                                                      |
| Priority notification               | Attention items and the channel rail state. No push notifications (no API).                                                                                                                                             | shell                                                                    |

Places where a different layout fits better:

- **Analytics tables:** a data workspace with a toolbar and a dense table.
- **Campaign and post detail:** a record page.
- **Templates and saved replies:** a library with an editor sheet.
- **Settings and channels:** cards.
- **Organization:** Clerk's profile.

---

## Deliverable 4: proposed application architecture

### 4.1 App shell

```
≥1280px
┌──────────────────┬─────────────────────────────────────────────────────────────┐
│ GUDZ  Marketing  │ Analytics / Campaigns        [⌕ Search ⌘K]   [Last 30 days ▾] │ top bar 56px
│ [Org switcher ▾] ├─────────────────────────────────────────────────────────────┤
│                  │                                                             │
│ ◇ Overview       │  content (max 1320px) — or a full-width workspace           │
│ ◇ Inbox          │  (inbox panes, data tables)                                 │
│ ANALYTICS        │                                                             │
│ ◇ Campaigns      │                                                             │
│ ◇ Breakdowns     │                                                             │
│ ◇ Conversions    │                                                             │
│ ◇ Ad accounts    │                                                             │
│ ORGANIC          │                                                             │
│ ◇ Social         │                                                             │
│ MESSAGING        │                                                             │
│ ◇ Saved replies  │                                                             │
│ ◇ Templates ▸    │  (WhatsApp, Instagram)                                      │
│ ───────────────  │                                                             │
│ ◇ Channels       │  (/connections)                                             │
│ ◇ Settings ▸     │  (WhatsApp, Instagram DMs, Organization)                     │
│ (avatar) Name    │  Clerk UserButton                                           │
└──────────────────┴─────────────────────────────────────────────────────────────┘
 sticky sidebar 240px, collapses to a 64px rail (kept in localStorage)
```

- **Workspace switcher:** Clerk `OrganizationSwitcher` (`hidePersonal`, lands on `/`), themed and placed at the top of the sidebar. This is real tenant switching.
- **Top bar:**
  - Breadcrumb.
  - ⌘K palette trigger.
  - On analytics routes only, the **global date-range control** (the FilterBar presets plus custom range) moves up here. The rest of FilterBar (platforms, accounts, granularity, compare) stays in the page toolbar. Same URL params.
- **Status:** `ConvexStatus` becomes a small connection dot in the sidebar footer, with the full text in a tooltip (decision 7). The role and error badges move into the account menu.
- **Phones (< 1024 px):** compact top bar (logo, org, search, avatar) plus a bottom dock (Overview, Inbox, Campaigns, Social, More), the same pattern as Control. The Sheet menu keeps the full navigation.

### 4.2 Navigation (real routes only)

| Group     | Item                    | Route                                                               | Role                |
| --------- | ----------------------- | ------------------------------------------------------------------- | ------------------- |
| —         | Overview                | `/`                                                                 | all                 |
| —         | Inbox                   | `/inbox` (plus `/whatsapp`, `/instagram/messages` as channel views) | all                 |
| Analytics | Campaigns               | `/campaigns`                                                        | all                 |
| Analytics | Breakdowns              | `/breakdowns`                                                       | all                 |
| Analytics | Conversions             | `/conversions`                                                      | all                 |
| Analytics | Ad accounts             | `/accounts`                                                         | all                 |
| Organic   | Social                  | `/social` (Instagram or YouTube)                                    | all                 |
| Messaging | Saved replies           | `/inbox/saved-replies`                                              | all (edit: editor+) |
| Messaging | Templates: WhatsApp     | `/whatsapp/templates`                                               | all (create: admin) |
| Messaging | Templates: Instagram    | `/instagram/messages/templates`                                     | all (edit: editor+) |
| Footer    | Channels                | `/connections`                                                      | all (act: admin)    |
| Footer    | Settings: WhatsApp      | `/whatsapp/settings`                                                | all (act: admin)    |
| Footer    | Settings: Instagram DMs | `/instagram/messages/settings`                                      | all (act: admin)    |
| Footer    | Settings: Organization  | `/organization`                                                     | Clerk-gated         |

- **Filter params:** links carry the analytics filter params only to analytics and organic routes. Today every link carries them. That is a URL behaviour change, so it needs your approval (decision 11).
- **Roles:** items are never hidden by role today, since everyone can view everything. The plan keeps that and keeps the action-level gating.

### 4.3 Page layouts

| Layout                  | Routes                                                                  | Structure                                                                                                                                                      |
| ----------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L1 Briefing             | `/`                                                                     | Attention strip, KPI strip, trend + spend split, top campaigns, messaging summary                                                                              |
| L2 Data workspace       | `/campaigns`, `/breakdowns`, `/conversions`, `/accounts`, `/social`     | Toolbar (filters, sort, density), sticky-header table (grid-aligned columns, sticky first column with row-hover background), pagination, inline "Updating" bar |
| L3 Record               | `/campaigns/[id]`, ad group, `/social/posts/[id]`                       | Breadcrumb, identity bar, KPI strip, chart, URL-bound tabs, context panel at `xl+`                                                                             |
| L4 Inbox workspace      | `/inbox`, `/whatsapp`, `/instagram/messages`, both conversation routes  | Channel rail, thread list, conversation pane, context panel (4.4)                                                                                              |
| L6 Library and settings | saved replies, both template pages, `/connections`, both settings pages | List or cards plus an editor in a right sheet (templates: full-height sheet with a sticky live preview)                                                        |
| L7 Auth                 | `/sign-in`, `/sign-up`, choose-organization                             | Gudz split frame (brand panel with dot grid and logo) plus the themed Clerk widget                                                                             |
| L8 System               | loading, error, not-found, legal                                        | Centred brand message with clear actions                                                                                                                       |

### 4.4 Inbox workspace (the Kinso centrepiece)

```
≥1280px
┌────────┬──────────────────────┬──────────────────────────────────┬───────────────┐
│ All    │ [All][WA][IG] filter  │ Meera Iyer · WhatsApp · +91 …    │ Contact       │
│ WhatsApp│ ───────────────────  │──────────────────────────────────│ Reply window  │
│  2 nos.│ ● Meera Iyer  2m      │  Today                           │  open · 21h   │
│ Instagram│  WA · Sunrise · open│  ┌ bubble ┐                      │ Account       │
│  1 acct│ ○ Vikram    1h        │        ┌ bubble ┐ delivered      │ Templates     │
│ ────── │  IG · templates only  │                                  │ Saved replies │
│ Settings│ …  Show more          │ [composer: text | saved | tmpl]  │ Settings      │
└────────┴──────────────────────┴──────────────────────────────────┴───────────────┘
```

- **Routing:**
  - A route group, `app/(dashboard)/(inbox)/…`, holds `inbox/`, `whatsapp/` (list and conversation) and `instagram/messages/` (list and conversation), with one `layout.tsx` that renders the rail and the thread list.
  - **URLs don't change.** Deep links from `threadHref`, notifications and docs keep working.
  - Settings and templates routes stay outside the group.
- **Channel filter:** moves into the URL (`?channel=whatsapp|instagram`). That's a new param, so it needs your approval (decision 4). `/whatsapp` and `/instagram/messages` become the channel-preselected views and keep their own data sources (`listConversations`) and badges.
- **Pane safety:** the conversation pane is keyed by `conversationId`, so `useAnalyticsQuery`'s kept-previous-data can't show, or send to, another conversation (1.3 item 5).
- **Composer:**
  - Pinned to the bottom, with a saved-replies and templates toolbar.
  - The draft is kept when the window closes, if decision 9 approves fixing D-M5.
  - `clientMessageId` and in-flight logic unchanged.
- **Context panel:** contact, reply window with countdown (`useNow`), account, channel actions, links to settings and templates. Data comes only from existing queries.
- **Shared adapter:** one visual `ConversationPane` with WhatsApp and Instagram adapters over the existing hooks. That removes the duplicated bubble, thread, reply-box and template-preview UI without merging any send logic.
- **Phones:** list, then conversation full screen with a back link (to `/inbox` if you came from it; that's D-M12), and the context panel as a bottom sheet.

### 4.5 Component architecture and tokens

```
app/globals.css           Gudz tokens: shadcn variable map (from landing) + Gudz @theme palette, shadows, radii, motion, reduced-motion
components/brand/         Logo, Wordmark, Glyph (+ glyph-map), BootSplash
components/ui/            shadcn primitives restyled in place (button, badge→tag tones, card→surface, input, select, tabs, sheet, dropdown, tooltip,
                          popover, table, skeleton, toggle-group, checkbox); new: dialog, textarea, command, avatar
components/shell/         AppShell, Sidebar (groups, collapse), TopBar (breadcrumb, palette, date range), MobileDock, CommandPalette, ConnectionDot
components/layout/        PageHeader, Toolbar, DataWorkspace, RecordLayout, ContextPanel, LibraryLayout, AuthFrame, SystemPage, Notice (tokenised tones)
components/messaging/     InboxLayout, ChannelRail, ThreadList, ConversationPane (+ whatsapp/instagram adapters), Composer, MessageBubble, TemplatePreview,
                          QuickReplyChips, ConfirmInline (one pattern), StarterGallery (one pattern)
components/analytics/     KpiStrip, DeltaChip, ValueText, TimeSeriesChart (one chart, brand palette, formatted axes), SpendShare, PerformanceTable
lib/                      unchanged logic (analytics, auth, connections, inbox, instagram, messaging, whatsapp)
```

- **Restyle in place first.** Every shadcn primitive keeps its file and API, so existing call sites and unit tests keep working.
- **Merge duplicated messaging UI** only in its own phase (9), behind the existing hooks.
- **Native `<select>`, radio and checkbox** inputs move to the Radix primitives. Keep the `name` and `value` semantics, and update the tests in the same change.
- **No new runtime dependency** except possibly `cmdk` for the palette. It's small and already used by Control, or the palette can be built on Radix Dialog plus a listbox (decision 6).

### 4.6 Loading architecture

| Layer                          | Today                                                                       | Proposed                                                                                                                                                                                                                                  |
| ------------------------------ | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| First load and session restore | Static shell from Next, then `OrgGate` states (checking, resolving) as text | Shell chrome (sidebar, top bar) renders at once. The content area shows the **Gudz loader** (wordmark plus bar) only while the gate is first resolving, with a status line after 3 s and a retry after 12 s (gate retry logic unchanged). |
| Org switch                     | Gate resolves again; children remount                                       | The same loader in the content area only, and the org name in the switcher updates at once                                                                                                                                                |
| Route change                   | `(dashboard)/loading.tsx` (generic skeletons)                               | A `loading.tsx` per route group that matches its layout (data workspace, record, inbox, library), plus a 2 px top-bar progress bar                                                                                                        |
| Data regions                   | Skeletons; "Updating…" rarely shows (D-A1)                                  | Skeleton presets per component. Once D-A1 and D-A2 are fixed (decision 9), an inline "Updating" bar keeps data visible on filter changes.                                                                                                 |
| Inbox                          | Skeleton list, "Show more"                                                  | Skeleton rows; "Show more" as a full-width row; "Show older" at the top of the pane keeps the scroll position                                                                                                                             |
| Actions                        | Button pending states and notices                                           | Button pending states; toasts for background outcomes (template submitted, connection refreshed). Notices stay for persistent states.                                                                                                     |
| Auth                           | Clerk widget loads late (LCP 3.3 s)                                         | Brand frame renders immediately; a skeleton of the widget's size until Clerk mounts (no layout shift)                                                                                                                                     |

### 4.7 Responsive behaviour

| Width     | Shell                 | Inbox                                       | Tables                                                    |
| --------- | --------------------- | ------------------------------------------- | --------------------------------------------------------- |
| ≥ 1536    | Sidebar               | Rail, list, pane, panel                     | Full columns                                              |
| 1280–1535 | Sidebar (collapsible) | Rail (icons), list, pane; panel as a toggle | Full                                                      |
| 1024–1279 | 64 px rail            | List and pane; panel in a sheet             | Low-priority columns hidden behind "Columns"              |
| < 1024    | Top bar plus dock     | List, then pane, then bottom-sheet panel    | Card rows or horizontal scroll with a sticky first column |

---

## Deliverable 5: route-by-route redesign matrix

| Existing route                              | Existing behaviour                               | Proposed layout          | Components needed                                             | Risk                                                  |
| ------------------------------------------- | ------------------------------------------------ | ------------------------ | ------------------------------------------------------------- | ----------------------------------------------------- |
| `/`                                         | KPIs, trend, split, top campaigns, notices       | L1                       | KpiStrip, Notice, TimeSeriesChart, SpendShare, attention list | Medium: filters, D-A1                                 |
| `/campaigns`                                | Sortable paginated table                         | L2                       | Toolbar, PerformanceTable, Pagination                         | Medium: D-A2, URL sort                                |
| `/campaigns/[id]`, ad group                 | Record with tabs                                 | L3                       | RecordLayout, Tabs, ContextPanel                              | Medium: notFound and parent validation                |
| `/breakdowns`, `/conversions`, `/accounts`  | Tables with tabs and filters                     | L2                       | DataWorkspace, Tabs, tables                                   | Low–medium                                            |
| `/social`, `/social/posts/[id]`             | Instagram or YouTube analytics, post record      | L2 / L3                  | Platform switch, KpiStrip, chart, media table                 | Medium: two day bases (UTC, Pacific)                  |
| `/inbox`                                    | Read-only thread index                           | L4                       | InboxLayout, ChannelRail, ThreadList                          | **High**: new layout route group                      |
| `/whatsapp`, `/instagram/messages`          | Channel lists                                    | L4 (preselected)         | Same                                                          | Medium                                                |
| conversation routes ×2                      | Thread, composer, templates                      | L4 pane                  | ConversationPane + adapters, Composer, TemplatePicker         | **High**: send rules, `clientMessageId`, stale pane   |
| `/inbox/saved-replies`                      | Library and editor                               | L6                       | LibraryLayout, Sheet, QuickReplyChips, ConfirmInline          | Medium: D-M1, D-M8                                    |
| `/whatsapp/templates`                       | Account select, list, builder, submit for review | L6                       | LibraryLayout, full sheet, TemplatePreview                    | **High**: Meta submission, D-M1                       |
| `/instagram/messages/templates`             | In-app templates                                 | L6                       | Same                                                          | Medium                                                |
| `/whatsapp/settings`                        | Embedded signup, numbers, disconnect             | L6                       | Channel card, ConfirmInline                                   | **High**: signup gesture and one-shot                 |
| `/instagram/messages/settings`              | Availability, enable or disable, ice breakers    | L6                       | Channel card, list                                            | Medium                                                |
| `/connections`                              | OAuth connect, discover, link, disconnect        | L6 "Channels"            | Channel cards, account picker, ConfirmInline                  | **High**: OAuth callback, fixed path                  |
| `/organization`                             | Clerk OrganizationProfile                        | Shell + Clerk appearance | —                                                             | Low                                                   |
| `/sign-in`, `/sign-up`, choose-organization | Clerk widgets                                    | L7                       | AuthFrame, Clerk appearance                                   | Medium: redirects, D-A10                              |
| `/privacy`, `/data-deletion`                | Legal text                                       | L8                       | Typography                                                    | Low (Meta App Review links point here; keep the URLs) |
| loading, error, not-found                   | Generic                                          | L8                       | SystemPage, BootSplash                                        | Low (D-A4, D-A6)                                      |
| Shell                                       | Header, flat sidebar, Sheet                      | AppShell                 | Sidebar, TopBar, MobileDock, CommandPalette                   | **High**: org gate, switcher, every route             |

---

## Deliverable 6: implementation phases

Phase-gated as before: plan → approval → implement → full validation (`npm run check`, `next build`, `npm run test:e2e`, the relevant journeys, `git diff --check`, leak scan) → report → commit with your exact message → stop. Each phase is one branch and PR from `main` in this repo.

| #   | Phase                               | Scope                                                                                                                                                                                                                                                                                                                       | Main files                                                                                                                                           | Acceptance and tests                                                                                              |
| --- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| 0   | **Live audit** (planning), **done** | Signed-in pass (1.8)                                                                                                                                                                                                                                                                                                        | —                                                                                                                                                    | Findings added to this plan. The remaining gap is the inbox with real threads, covered by seeded data in Phase 1. |
| 1   | **Safety net**                      | Screenshot baselines for every route and the main dialogs at 4 widths; role journeys (viewer, editor, admin); accessibility baseline. Run against the local Convex backend with `dev:seed` and the dev token, clock frozen in the browser, volatile numbers masked. A Convex-mock harness is the alternative (decision 13). | `tests/e2e/visual.spec.ts`, `tests/e2e/roles.spec.ts`, `tests/e2e/support.ts`                                                                        | Suite passes on unchanged `main` twice with no diffs                                                              |
| 2   | **Brand foundation**                | Instrument Sans and JetBrains Mono; shadcn variables mapped to Gudz; Gudz `@theme` palette, shadows, radii, motion, reduced motion; logo, favicon, product name (decision 1); Clerk `appearance`; remove dead `dark:` variants (decision 10)                                                                                | `app/layout.tsx`, `app/globals.css`, `components/brand/*`, `app/favicon.ico`                                                                         | Visual diff is brand-only; unit tests green; contrast checks pass                                                 |
| 3   | **Primitives**                      | Restyle `components/ui/*` in place; add Dialog, Textarea, Command, Avatar; tokenised Notice tones; DeltaChip and ValueText colours to tokens; one ConfirmInline pattern; EmptyState titles as headings                                                                                                                      | `components/ui/*`, `notices.tsx`, `delta-chip.tsx`, `value-text.tsx`, `empty-state.tsx`                                                              | No hard-coded palette classes left (grep check); keyboard tests for menus, selects and dialogs                    |
| 4   | **Shell and navigation**            | Grouped sticky sidebar with collapse; top bar with breadcrumb, palette and date range; themed org switcher; connection dot; mobile dock; root `app/error.tsx` (D-A4, if approved); filter params on nav links (decision 11)                                                                                                 | `app-shell.tsx`, `nav.tsx`, `components/shell/*`, `app/error.tsx`                                                                                    | Org-gate journeys green; org switch lands on `/`; no horizontal scroll at any width                               |
| 5   | **Auth and loading**                | AuthFrame plus Clerk appearance; sign-in redirect fix (D-A10, if approved); Gudz loader in the gate; per-group `loading.tsx`; top progress bar                                                                                                                                                                              | `components/auth/auth-page.tsx`, sign-in, sign-up, session-tasks, `org-gate.tsx` (render only), `loading.tsx` files, `proxy.ts` (only with approval) | Signed-out visit lands on `/sign-in` (if fixed); no layout shift while Clerk mounts                               |
| 6   | **Overview**                        | L1 briefing from existing data                                                                                                                                                                                                                                                                                              | `overview-view.tsx` + new pieces                                                                                                                     | Every number traces to an existing query                                                                          |
| 7   | **Analytics workspaces**            | Campaigns, detail pages, breakdowns, conversions, accounts; FilterBar; one chart with brand palette and formatted axes; grid-aligned tables; D-A1, D-A2, D-A7 if approved                                                                                                                                                   | `views/*`, `performance-table.tsx`, `filter-bar.tsx`, `time-series-*`                                                                                | URL contracts unchanged; sort, page size and tabs keep their state                                                |
| 8   | **Organic**                         | Social (both platforms), post record                                                                                                                                                                                                                                                                                        | `social-*`, `organic/*`                                                                                                                              | Day-basis notes kept                                                                                              |
| 9   | **Inbox workspace**                 | Route-group layout; channel rail; thread list; shared ConversationPane with adapters; pinned composer; context panel; `?channel` (decision 4); D-M1, D-M2, D-M3, D-M5, D-M12 if approved                                                                                                                                    | `app/(dashboard)/(inbox)/…`, `components/messaging/*`, the two conversation views                                                                    | Send rules, limits, `clientMessageId` and stale-pane tests; deep links unchanged; mobile list then pane           |
| 10  | **Messaging tools and channels**    | Saved replies, both template libraries, WhatsApp and Instagram settings, `/connections` as Channels; D-M8, D-M9, D-M11 if approved                                                                                                                                                                                          | respective views, `connections/*`                                                                                                                    | Embedded signup and OAuth journeys green; template submit needs an explicit click                                 |
| 11  | **Organization, legal, system**     | Clerk profile appearance, legal pages, not-found (D-A6)                                                                                                                                                                                                                                                                     | —                                                                                                                                                    | —                                                                                                                 |
| 12  | **Responsive and accessibility**    | 375–1920 px, focus, contrast, live region for new messages, link names                                                                                                                                                                                                                                                      | as needed                                                                                                                                            | No serious or critical axe issues                                                                                 |
| 13  | **Visual regression and QA**        | Final baselines; performance budget (no JS growth over +5 % per route; LCP on `/sign-in` not worse); prod smoke on a preview deploy                                                                                                                                                                                         | —                                                                                                                                                    | Your approval of the visual set                                                                                   |

Phases 2–5 are foundations and must run in order. After that, 6–8 and 9–10 can run in parallel tracks (different files).

---

## Deliverable 7: risk assessment

| Area                   | What could break                                                                                                 | Guard                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Org gate and switching | Mounting content before `ready`; keeping state across orgs; changing the switcher's landing page                 | Gate untouched; journeys for switching; content remounts per org             |
| OAuth (`/connections`) | Moving the path; double `completeConnect`; dropping callback params before parsing                               | Path frozen; callback specs; the connections journey config                  |
| Embedded signup        | Async before `start()`, so the popup is blocked; SDK loaded for non-admins                                       | Click handler unchanged; admin-only load kept                                |
| Sending                | Stale pane sends to the previous conversation; `clientMessageId` reset; double send; limits lost while restyling | Pane keyed by id; send specs per channel; limits shown from the same helpers |
| Templates              | Enter submits to Meta (D-M1); unsupported templates selectable                                                   | Explicit submit button only; picker rules unchanged                          |
| Route groups           | A new `(inbox)` group changes the layout tree, and the gate or Suspense boundaries reset                         | Groups add a layout only; URL and segment params unchanged; journeys         |
| URL contracts          | Filter params dropped or added on links; `replace` vs push                                                       | Link specs; decision 11                                                      |
| Clerk theming          | `appearance` hides a required element or label; the org switcher's `hidePersonal`                                | Visual and role journeys; no element removal                                 |
| Tests                  | Accessible names change while restyling                                                                          | Update unit tests in the same PR; names in the restyle checklist             |
| Performance            | Fonts (2 families) and palette additions; a chart duplicated per route                                           | `next/font` subsets; one chart component; per-route bundle report            |
| Prod-only state        | You work directly on prod (no staging)                                                                           | Each phase on a Vercel preview deploy first; prod only after approval        |

---

## Deliverable 8: recommendation

- **Direction:** Gudz Marketing should look like the same product family as Gudz Control and gudz.in: the exact landing tokens through shadcn's variables, Instrument Sans, tactile blue buttons, hairlines, soft shadows, dense calm data views, and the dot grid only on auth, empty and system screens.
- **Shell:** a grouped, sticky, collapsible left sidebar with the real Clerk workspace switcher on top; a top bar with breadcrumb, ⌘K and the date range; a phone dock.
- **The big change is the inbox.** Merge the three thread lists and two conversation UIs into one Kinso-style workspace (channel rail, thread list, conversation pane, context panel) using only the APIs that exist, with URLs unchanged.
- **Analytics:** data workspaces and record pages with one brand chart.
- **Settings and channels:** a consistent library and card pattern.
- **Most important decisions:**
  1. Fix the three defects that would undermine the new loading and composer behaviour before restyling those areas: D-A1, D-A2, D-M1.
  2. Never fake missing capabilities (unread, previews, search, media). List them for the backend.
  3. Keep every URL, OAuth path and send rule.
  4. Restyle primitives in place before merging any duplicated UI.

### Decisions needed

1. **Product name in the UI:** "Gudz Marketing" (landing) instead of "Marketing" / "Marketing Microservice"?
2. **Icons:** keep Lucide at a 1.5 px stroke plus Gudz glyphs for identity (no new dependency, recommended), or switch to Tabler to match Control?
3. **Design-system sharing with Control:** copy the tokens now (recommended), or start a shared package later? They're in different repos.
4. **Inbox:** route-group workspace with a persistent thread list, and a new `?channel` param?
5. **`/whatsapp` and `/instagram/messages`:** keep them as channel-preselected inbox views (recommended), or keep them as separate pages?
6. **⌘K palette:** navigation, recent records and actions only (no server search). Add `cmdk`, or build it on Radix?
7. **"Convex: service" badge:** change it to a connection dot with a tooltip?
8. **Overview messaging summary:** derive "reply windows closing soon" from `listThreads`?
9. **Defects:** fix D-A1, D-A2 and D-M1 first in a small separate PR (recommended)? Which others (D-A3–D-A10, D-M2–D-M12), and when?
10. **Dark mode:** remove the dead `dark:` variants (brand is light only)?
11. **Nav links:** carry analytics filter params only to analytics and organic routes?
12. **Backend follow-ups (not this revamp):** unread state, last-message preview, conversation search, per-account filter, media, `listConversations` robustness (D-M4).
13. **Phase 1 test approach:** local Convex backend with seed data (exists, slower, needs an idle backend) or a Convex-mock harness (new work, deterministic)?
14. **Inbox visuals with real threads:** seed a test organization with WhatsApp and Instagram conversations (local backend), or point me at the organization that has the real 2026-11-03 WhatsApp traffic, read only?
15. **Startup speed:** include the preconnect hints and a check of the double token fetch (frontend only) in Phase 5? Live: 4.5 s to content on a warm reload.
16. **Gudz Control branch** (`feat/control-redesign` in `V:\delivery-erp-control-redesign`, 2 local commits): keep it for later or delete it?
