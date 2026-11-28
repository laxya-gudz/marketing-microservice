# 4. Local development

Full guide: [`docs/setup.md`](../docs/setup.md). This is the short version plus what the
previous owner learned the hard way.

## First run

1. Install **Node 22.12+**, npm 10+, then `npx playwright install chromium`.
2. `npm install`
3. `npm run dev:backend` (this is `convex dev`) and keep it running. The first time, choose a
   **local** deployment (data in `.convex/`, served on `127.0.0.1:3210`). It writes
   `CONVEX_DEPLOYMENT`, `NEXT_PUBLIC_CONVEX_URL` and `NEXT_PUBLIC_CONVEX_SITE_URL` into
   `.env.local`. On Windows, set `CONVEX_TMPDIR` if the repo is on a different drive.
4. In a second terminal: `npm run dev:auth setup`. It creates a local signing key in `.dev-keys/`
   (git-ignored), trusts it in the local backend, sets a local `TOKEN_ENCRYPTION_KEYS` and writes
   a 30-day dev sign-in token for org `dev-org` (admin) into `.env.local`. With this token the app
   runs without Clerk.
5. Optional: `npm run dev:seed` for mock ad accounts, campaigns and Instagram data
   (`--resync` to sync again). It only works while the local backend is in `mock` mode.
6. `npm run dev:frontend`, then open http://localhost:3000.

To sign in with Clerk locally instead, remove the dev token from `.env.local` and set the Clerk
development keys (see [`docs/api/auth.md`](../docs/api/auth.md)).

## Rules

- **Secrets go only into the Convex deployment's settings** (`npx convex env set NAME value` for
  local, the Convex dashboard for production). `.env.local` holds public values only.
- **Keep the local backend in `PROVIDER_MODE=mock`** unless you deliberately test against real
  platforms. The previous owner's local backend was switched to `live` (with real Meta and Google
  test credentials), which makes `dev:seed` fail and lets local syncs call real APIs.
- **Never run `npx convex codegen`**: it tries to start the local backend in a way that clashes
  with a running one. `convex dev` regenerates `convex/_generated/` itself (committed to git). If
  you add a Convex file while no backend runs, add its two lines to
  `convex/_generated/api.d.ts` by hand, following the existing entries.
- **Never point `dev:auth`, `dev:seed` or `test:live` at production.** The scripts refuse
  non-local deployments (`scripts/local-convex-guard.mjs`); keep it that way.
- A large local database starts slowly. If `convex dev` times out on start, use
  `CONVEX_LOCAL_BACKEND_STARTUP_TIMEOUT_SECS=900 npx convex dev`.
- If a dynamic route returns 404 in development, delete `.next/dev` and restart.

## Checks before every commit

| Command                                                                           | What                                                               |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `npm run typecheck`                                                               | Route types, app and `convex/` TypeScript                          |
| `npm run lint`                                                                    | ESLint, including architecture rules                               |
| `npm run format:check`                                                            | Prettier                                                           |
| `npx vitest run --project unit --project convex --project tooling --maxWorkers=3` | All unit, backend (convex-test) and lint-guard tests (about 5,000) |
| `npx next build`                                                                  | Production build                                                   |
| `npm run test:revamp`                                                             | Local only: screenshot, role and accessibility tests (about 270)   |
| `E2E_DASHBOARD_DATA=1 npx playwright test`                                        | Local only: end-to-end tests against seeded data                   |
| `git diff --check`                                                                | Whitespace                                                         |

Notes:

- `npm test` runs the same three Vitest projects. A bare `npx vitest run` also includes the
  `live` project, which needs a running local backend: avoid it.
- `--maxWorkers=3` avoids timeouts on a busy laptop (the ESLint-based guard tests are slow).
- The screenshot tests (`tests/revamp/`) compare against PNGs in
  `tests/revamp/__screenshots__/win32/`; they were recorded on Windows. After an intended UI
  change, re-record with `npm run test:revamp:update` and look at every changed image.
- **Known failure:** `tests/e2e/dashboard-data.spec.ts:23` fails because the seeded dev data ends
  on 2026-10-21. It is not a product bug.
- CI (`.github/workflows/ci.yml`) runs typecheck, lint, format, the Vitest projects and a
  Playwright smoke test (no backend) on every pull request and every push to `main`.
