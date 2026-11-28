# Handover: Gudz Marketing (marketing-microservice)

Written on 2026-11-28, the previous owner's last working day. Start here. This folder explains
what the app is, how it was built, how it runs in production and how it was being used, so the
next developer can pick it up without the original author.

> This repository is **public** on GitHub. Nothing in this folder (or anywhere in the repo) may
> contain secrets. Secret values live only in the Convex and Vercel dashboards.

## What it is, in one paragraph

**Gudz Marketing** is a multi-tenant web app for a business's marketing team. Each organization
connects its own accounts and gets one dashboard: paid ads (Google Ads, Meta Ads) converted to
one reporting currency, organic social results (Instagram, YouTube), and one shared inbox for
customer conversations (WhatsApp Business, Instagram direct messages) with templates and saved
replies. It is built with **Next.js 16** (frontend, hosted on **Vercel**), **Convex** (backend,
database, scheduled sync jobs, webhooks) and **Clerk** (sign-in and organizations).

- Live app: https://marketing-microservice.vercel.app (sign-in required)
- Code: https://github.com/Vishesh-Gudz/marketing-microservice (branch `main` = production)
- Backend: Convex deployment `steady-loris-267` (production)

## Read in this order

| #   | File                                                               | What you get                                                   |
| --- | ------------------------------------------------------------------ | -------------------------------------------------------------- |
| 1   | [01-product-and-status.md](01-product-and-status.md)               | Every page and integration, and what works today               |
| 2   | [02-architecture.md](02-architecture.md)                           | How the code is organised and how data flows                   |
| 3   | [03-history.md](03-history.md)                                     | How and in what order it was built (with commit ids)           |
| 4   | [04-local-development.md](04-local-development.md)                 | Run it on your machine, test it                                |
| 5   | [05-deployment-and-operations.md](05-deployment-and-operations.md) | Release to production, settings, checking production           |
| 6   | [06-accounts-and-access.md](06-accounts-and-access.md)             | Every external service and account, and how to take them over  |
| 7   | [07-open-items.md](07-open-items.md)                               | Unfinished work, pending reviews, known issues                 |
| 8   | [08-how-we-worked.md](08-how-we-worked.md)                         | The working method (AI-assisted, phase by phase) and its rules |
| —   | [plans/](plans/)                                                   | The original planning documents of the later features          |

The repo's own documentation in [`docs/`](../docs/) is detailed and stays the reference for
each area (22 architecture decision records in [`docs/adr/`](../docs/adr/)). This folder is the
map; `docs/` is the territory.

## The five things to know first

1. **There is no staging.** `main` is production. A push to `main` deploys the website on Vercel
   automatically. The backend (Convex) is deployed by hand **before** pushing when `convex/`
   changed. See [05](05-deployment-and-operations.md).
2. **Secrets are only in Convex and Vercel settings**, never in the repo. `.env.local` holds
   public values only.
3. **Platform behaviour that was never checked with a real account is marked PROVISIONAL** in
   the docs and code. Treat it as unverified, not as fact. See [07](07-open-items.md).
4. **Several Meta App Reviews are not finished.** Until they are approved, Meta Ads, Instagram
   and WhatsApp work only for people with a role on the Meta apps. See [07](07-open-items.md).
5. **All third-party accounts were opened by the previous owner.** Access must be transferred
   (checklist in [06](06-accounts-and-access.md)), or the next person cannot deploy or change
   settings.

## Handover checklist for the departing owner (do before leaving)

- [ ] Give the successor admin access to: the GitHub repo, the Vercel project, the Convex team
      and project, the Clerk application, the Meta business portfolio and its apps, and the
      Google Cloud projects (details in [06](06-accounts-and-access.md)).
- [ ] Hand over the demo video, which exists only on the old PC (`out/demo-video/`, ignored by
      git); see [01](01-product-and-status.md#demo-video).
- [ ] Decide whether the GitHub repo should stay public.
- [ ] After access is transferred, sign out of and revoke your personal tokens on the old PC
      (Convex CLI login, GitHub credentials, any deploy keys you created), and ask the successor
      to rotate the app secrets stored in Convex (see
      [06 › Security after the handover](06-accounts-and-access.md#security-after-the-handover)).
