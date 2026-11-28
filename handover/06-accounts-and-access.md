# 6. Accounts, services and access

Every service below was set up by the previous owner. Ids here are the public identifiers that
appear in URLs and login dialogs; **secrets are only in the Convex and Vercel settings**.

## Services

| Service          | What                                                                                                         | Notes                                                                                                                                                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GitHub**       | Repo `Vishesh-Gudz/marketing-microservice` (**public**)                                                      | `main` = production. CI in `.github/workflows/ci.yml`. Vercel is connected to this repo.                                                                                                                                      |
| **Vercel**       | Team `vishesh-gudzs-projects`, project `marketing-microservice`                                              | Deploys `main` to production automatically; other branches get protected preview builds. No custom domain (uses `vercel.app`).                                                                                                |
| **Convex**       | Team `vishesh-t`, project `marketing-microservice`                                                           | Production `steady-loris-267`. Also: staging project `marketing-microservice-staging` (`gallant-bear-543`, unused), a cloud dev deployment `outgoing-scorpion-387` (once used for a runtime check and Google Ads validation). |
| **Clerk**        | Application "Marketing-Microservice", **development instance** (`golden-grizzly-9293.accounts.dev`)          | Organizations on, personal accounts off, roles admin/editor/viewer. A JWT template named `convex` issues the token Convex verifies. A Clerk production instance needs a custom domain (see [07](07-open-items.md)).           |
| **Meta**         | Business portfolio **Hyperion Future Tech Ventures Private Limited** (business verification done 2026-11-03) | Three apps, below.                                                                                                                                                                                                            |
| **Google Cloud** | Two projects: one for the **Google Ads** OAuth client, one for the **YouTube** OAuth client                  | Kept separate on purpose, so a YouTube disconnect can never revoke Google Ads access. The YouTube consent screen is still in "Testing".                                                                                       |

### Meta apps

| App                                     | App id           | Used for                                                           | State                                                                                                                                                                                                           |
| --------------------------------------- | ---------------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ads app ("Ads Microservice")            | 1119753127422579 | Meta Ads reporting (`ads_read`), `META_*` settings                 | App Review in progress: `ads_read` + Marketing API Access Tier                                                                                                                                                  |
| Instagram app ("IGM messages")          | 2262054407710105 | Instagram DMs and organic analytics (Unified Login), `INSTAGRAM_*` | Published (Standard Access). Facebook Login for Business configuration 2144265229797946 must contain `instagram_basic`, `instagram_manage_messages`, `instagram_manage_insights`. App Review not yet submitted. |
| WhatsApp app                            | 1105715415415492 | WhatsApp Cloud API and Embedded Signup, `WHATSAPP_*`               | Published 2026-11-03 (Standard Access). Embedded Signup configuration 1459798522932483. Tech Provider App Review open.                                                                                          |
| "Marketing WP Test" (another portfolio) | 1664288718398600 | Early WhatsApp tests only (October)                                | Development mode; no longer used by production                                                                                                                                                                  |

Each app's settings must keep: privacy policy URL `https://marketing-microservice.vercel.app/privacy`,
data deletion URL `https://marketing-microservice.vercel.app/data-deletion`, the OAuth redirect
`https://steady-loris-267.convex.site/oauth/callback`, and the webhook URLs listed in
[05](05-deployment-and-operations.md#production-at-a-glance).

### Legal identity

The app is operated by **Hyperion Future Tech Ventures Private Limited** (Gurugram, India),
contact `hello@gudz.in`. These details are in `lib/legal/company.ts` and shown on the privacy
and data-deletion pages; change them there if the company or contact changes.

## Taking over access (checklist)

The new owner needs admin rights in each place. The departing owner grants them; nobody else can.

- [ ] **GitHub:** add the successor as a collaborator with admin rights, or transfer the
      repository to a company organization (Settings → Danger zone → Transfer).
- [ ] **Vercel:** invite the successor to the team (Owner or Member with deploy rights), or
      transfer the project.
- [ ] **Convex:** invite the successor to the team with admin rights.
- [ ] **Clerk:** invite the successor to the Clerk application's organization/workspace as admin.
- [ ] **Meta:** in Business Settings of the Hyperion portfolio, give the successor full control,
      and add them as Administrator on each of the three apps (App roles → Roles). App Review
      submissions and webhooks are managed per app.
- [ ] **Google Cloud:** add the successor as Owner on both projects (Google Ads client and
      YouTube client).
- [ ] **Email:** make sure someone reads `hello@gudz.in` (Meta and Google send review results and
      policy notices there or to the app contact email).

## Security after the handover

Do these once the successor has working access:

- The departing owner signs out of everything on their machine and **revokes personal tokens**:
  the Convex CLI login (Convex dashboard → profile → personal access tokens), GitHub credentials
  and tokens, and any Convex deploy keys they created.
- The successor **rotates the app secrets** that the departing owner knew: `META_APP_SECRET`,
  `INSTAGRAM_APP_SECRET`, `WHATSAPP_APP_SECRET` (reset in each Meta app, then update Convex),
  `GOOGLE_CLIENT_SECRET` and `YOUTUBE_CLIENT_SECRET` (Google Cloud → Credentials), the webhook
  verify tokens, and the Clerk secret key (Clerk dashboard, then Vercel). Update the matching
  Convex or Vercel variable immediately after each reset, one at a time, and check that
  webhooks and syncs still work. Before resetting a platform secret, check that platform's
  documentation on whether existing connections survive it; plan a reconnect if they do not.
- `TOKEN_ENCRYPTION_KEYS` encrypts every stored platform token. **Never replace or remove the
  current key**: rotate by _adding_ a new version (new writes use it, old rows still decrypt), as
  described in [`docs/security/credentials.md`](../docs/security/credentials.md). Retiring old
  versions needs a re-encrypt job that does not exist yet.
- Review who is a member of the production Clerk organizations, and consider making the GitHub
  repo private and protecting `main` (require pull requests and green CI).
