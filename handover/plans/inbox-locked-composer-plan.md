# Locked composer plan (L1)

Asked 2026-11-09 after the user, on prod, could not find the message box in two WhatsApp
conversations whose 24-hour window had closed ("why i am not able to send msges here?? no msg
typing box?"). Nothing is broken: WhatsApp allows free-form replies only within 24 hours of the
customer's last message, and since K3 the reply box is hidden when the window is closed and no
draft exists. The notice above it reads as a status message, not as "the box is here but paused".

Goal: when replying is paused, the reply area still looks like a message box, says plainly why it
is locked, when it unlocks, and what can be done now. Frontend only.

## Today

| State                                            | What the reply area shows                                              |
| ------------------------------------------------ | ---------------------------------------------------------------------- |
| WhatsApp, window closed, customer wrote before   | grey notice "The 24-hour reply window is closed" + "Choose a template" |
| WhatsApp, customer never wrote                   | grey notice "Waiting for the customer to write" + "Choose a template"  |
| WhatsApp or Instagram, closed with a typed draft | notice + read-only draft + "Discard draft" (D-M5)                      |
| WhatsApp number cannot send (D-M3)               | amber notice + settings link, nothing else                             |
| Instagram, window closed or never opened         | grey notice only (Instagram templates also need an open window)        |
| Instagram account cannot send                    | amber notice + settings link                                           |
| Viewer role                                      | one line of text "Only editors and admins can reply."                  |
| Window open                                      | saved replies, message field, Send (+ template button on WhatsApp)     |

## Proposal

A **locked message box**: a panel the size and shape of the message field (min-h-20, rounded,
dashed line border, canvas tint) with a lock icon, in the place where the field normally is. It
is text, not a form control (decision 1), so screen readers read it in order under the "Reply"
heading. The grey `ComposerNotice` for the closed tone is replaced by it.

```
┌ Reply ───────────────────────────────────────────────────────────────┐
│ ┌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐ │
│ ╎ 🔒 The 24-hour reply window is closed                            ╎ │
│ ╎ Vishesh last wrote on Tuesday at 07:17. You can type here again  ╎ │
│ ╎ as soon as they write. Until then, WhatsApp allows only approved ╎ │
│ ╎ templates.                                                       ╎ │
│ └╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘ │
│ [▤ Choose a template]                                                │
└──────────────────────────────────────────────────────────────────────┘
```

Wording (titles unchanged, so the header chip, tests and habits stay aligned):

- WhatsApp closed: "{Contact} last wrote {today / yesterday / on Tuesday / on Oct 21} at {07:17}.
  You can type here again as soon as they write. Until then, WhatsApp allows only approved
  templates."
- WhatsApp never wrote: "You can type here once {Contact} writes to this number. Until then,
  WhatsApp allows only approved templates."
- Instagram closed: "{Contact} last wrote … You can type here again as soon as they write.
  Instagram allows replies only within 24 hours of the customer's last message."
- Instagram never wrote: "You can type here once {Contact} messages this account."
- With a kept draft (D-M5): the locked panel's title line sits above the read-only draft; the
  existing draft note and "Discard draft" stay.
- Without `lastInboundAt` (older records): today's sentence ("The customer last wrote more than
  24 hours ago …").

The box unlocks by itself: the conversation query is live and the window is re-checked on a
timer, so when the customer writes the locked panel turns back into the message field without a
reload (already true today; L1 adds a unit test for it).

Unchanged: the header chip, the amber "replies unavailable" notices (decision 3), the open-window
composer, the template picker and its flow, every API call.

## Changes

- `components/dashboard/messaging/conversation.tsx`: `LockedComposer({ title, children })`
  (lucide `Lock`, already a dependency) replacing `ComposerNotice tone="closed"`; `ComposerNotice`
  keeps the unavailable tone. Optional `LockedComposer` use for viewers (decision 4).
- `lib/inbox/conversation-time.ts`: `lastWrote(iso, now, tz)` returning "today at 07:17",
  "yesterday at 07:17", "on Tuesday at 07:17", "on Oct 21 at 07:17" (reuses `dayLabel` and
  `clockTime`), with tests.
- `components/dashboard/views/whatsapp-conversation-view.tsx` and
  `instagram-conversation-view.tsx`: the closed branch renders `LockedComposer` with the
  contact's name and `lastInboundAt`; the draft case passes the title down.
- `components/dashboard/whatsapp/reply-box.tsx`, `instagram/reply-box.tsx`: no logic change
  (they already render nothing when closed without a draft).

No backend, schema, API, permission or environment change. `lastInboundAt` is already returned by
both `getConversation` queries.

## Tests and validation

- Unit: view tests for each locked state (title, last-wrote line, no textbox, template button on
  WhatsApp only, unlock when `serviceWindowExpiresAt` moves forward), `lastWrote` cases, viewer
  case.
- Revamp: the closed WhatsApp test asserts the locked box; new Instagram closed test; screenshots
  `whatsapp-conversation-closed-1440` (re-recorded), new `whatsapp-conversation-closed-375` and
  `instagram-conversation-closed-1440`; axe on WhatsApp closed (existing), Instagram closed (new),
  WhatsApp closed at 375 (new).
- Full validation as usual: unit, revamp, e2e (known `dashboard-data.spec.ts:23`), typecheck,
  lint, prettier, `next build`, `git diff --check`, leak scan, JS size (expected under +0.5 KB).

## Decisions

1. Locked box look: **(A, recommended)** a text panel shaped like the field with a lock icon;
   (B) a disabled textarea with placeholder text (looks most like a box, but disabled fields are
   skipped by keyboard and placeholder text is low-contrast and not reliably announced).
2. Show when the customer last wrote inside the box: **yes (recommended)** / no.
3. "Number cannot send" (WhatsApp) and "account cannot send" (Instagram): **keep the amber
   notice (recommended)**, since the fix is in settings, not waiting / also use the locked box.
4. Viewers: **same locked look with "Only editors and admins can reply." (recommended)** / leave
   the plain line.
5. Delivery: **one phase L1 on `feat/inbox-locked-composer`, commit and deploy on your word
   (recommended)**.

## Gates

Plan approval → implement exactly the approved version → full validation → report with the
suggested commit message → commit on your word → deploy on your word (fast-forward main, push,
Vercel + CI, prod check on the user's real closed conversation in org "gudz" is yours to look at;
I check in the pane's org).
