# 3. How it was built

The app was built between September and November 2026 by one developer working with an AI coding
assistant (Claude Code), phase by phase, each phase planned, approved, implemented, validated and
committed on its own (see [08-how-we-worked.md](08-how-we-worked.md)). Dates are 2026. Commit ids
are on GitHub; `git show <id>` gives the full change.

## Foundations (to 30 September)

- **Phases 0–9** on separate `phase-*` branches: Convex backend, tenancy, canonical data model,
  connections and encrypted credentials, the sync engine, analytics, the first dashboard, the
  Meta Ads provider (Phase 8) and the Google Ads provider (Phase 9). Platform semantics were
  marked provisional because no real ad account was available yet.
- **Phase 10, Instagram organic** (Instagram Login): infrastructure 2ec20e5 (09-28), data sync
  0508187, analytics API 2ec5a2e (09-29), `/social` dashboard 1d7ae14 (09-30).
- 09-30: everything merged into `main` as 6dbf163 (before that `main` held only the initial
  commit). ADRs 0001–0011 describe these phases.

## Real accounts and production (October)

- **10-20/21 Google Ads:** developer token removed after Google's access-model change (53bff75);
  a guarded tester tool (2fc5a25); the Connections page (c3c59cc, `main` b14df3c); disconnect fix
  (b499e8f, `main` 885927d). Real Google sign-in and account discovery verified.
- **10-21/22 Meta Ads:** backend readiness, provider-aware Connections UI, Playwright journey and
  a callback fix (1fabac6, 14f64fb, 6af75de, 76d6308), merged as `main` 4358078.
- **10-22 First production deploy:** Convex production `steady-loris-267` and the Vercel project
  (imported from GitHub).
- **10-22 Standalone SaaS sign-in with Clerk** (ADR 0012): PR #1, `main` 0e6af15, live.
- **10-22 to 10-24 WhatsApp inbox** (ADR 0013–0015): inbound webhook (PR #2), hardening (PR #3),
  lifecycle and Embedded Signup connect UI (PR #4, #5), sending and inbox UI (PR #6, `main`
  b73b3ad). First real inbound message on 10-23. The decision was made to work without staging.
- **10-28 YouTube organic** (ADR 0016): checkpoints 1–7 (127913e … 84dfec7) plus revoke auditing
  2b24bd2. Real connect, sync, dashboard and disconnect verified on production.
- **10-30 Instagram DMs and the unified inbox** (ADR 0017, 0018): `main` 8302e93.
- **10-31 Instagram with Meta's "Unified Login"** (new Meta apps can only use it): a9378ae, and
  the Instagram card on Connections ca62827.

## Going live with Meta (early November)

- **11-03:** public privacy and data-deletion pages (2df7b57, 99f6f37) so the Meta apps could be
  published; WhatsApp app published and a real WhatsApp round trip verified; business
  verification done; WhatsApp coexistence with the Business app (4c98dc0, ADR 0019); WhatsApp
  templates (98f80da, ADR 0020); reply tools: saved replies, quick replies, ice breakers, Human
  Agent switch (3bbff9c, ADR 0021). First real Instagram DM loop verified.
- **11-04:** Instagram templates with buttons and cards (7f620bd, ADR 0022).

## Redesign (November)

- **11-04 to 11-07 frontend revamp, "Gudz Marketing"** (13 phases: f7e041f, ac15664, 0680756,
  399e22d, 0744d83, 98d9540, a5438f8, 538f7d1, e42510d, 0e1867b, f6cb2c4, 99df6ac, 261f446):
  brand, components, shell, loading states, every page, responsive layouts, accessibility, with
  screenshot and accessibility tests for each. Live on 11-07. Sign-in page in the Gudz Control
  format (88b7fe1).
- **11-07 to 11-09 inbox redesign** inspired by Kinso: colour channel logos (d105101), one inbox
  workspace (95dbf44), conversation pane (4756983), phones and accessibility (fa06b50), locked
  reply box when the 24-hour window is closed (0776775).

## Latest work

- **11-09 Reporting currency (4e89adf):** organizations default to INR and India time, admins can
  change it on the Organization page; the three production organizations were switched once.
- **11-10 Organic analytics:** Instagram analytics for Unified Login connections (cbe05e1) and
  YouTube per-video analytics, totals, chart and video page (a31ff0f).
- **11-12 Sign-in redirect (b93e098):** signed-out visitors go to the app's own `/sign-in`.
- **11-25 Demo video** (outside the repo, see [01](01-product-and-status.md#demo-video)).
- **11-27** Old local scratch copies of the repo were deleted; only the main checkout remains.

Production today: Convex runs a31ff0f, Vercel runs `main` b93e098 (the frontend-only fix after it
did not need a backend deploy).
