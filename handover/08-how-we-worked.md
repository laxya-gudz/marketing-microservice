# 8. How the project was run

## The method

The previous owner built the app with **Claude Code** (an AI coding assistant), steering every
step. The rules below kept the work safe while releasing straight to production. They are worth
keeping, with or without an AI assistant.

1. **Plan first, in writing.** Each feature started as a plan: the problem (with evidence from
   the code), the proposed change split into checkpoints, the decisions to take (with a
   recommendation), scope fences (what must not change), validation and the release steps.
   No code was changed while planning. Examples are in [`plans/`](plans/).
2. **Explicit approval** of the plan and every decision before implementing.
3. **Implement exactly the approved scope.** Anything else found on the way was reported
   separately, not fixed silently.
4. **Full validation** before reporting: typecheck, lint, format, all unit/backend/guard tests,
   production build, screenshot and accessibility tests for UI changes, a secret scan of the diff,
   and `git diff --check` (see [04](04-local-development.md#checks-before-every-commit)).
5. **Report** what changed, what was checked, what failed and what could not be verified.
6. **Commit** only after approval, one commit per checkpoint, with a plain, descriptive message
   (`feat: …`, `fix: …`). Never push without being asked.
7. **Release on request** in the fixed order: backend first, then `main` (see
   [05](05-deployment-and-operations.md#how-to-release)), then check Vercel, CI and the live site.

## Conventions

- **Honesty about the platforms.** Anything about Meta, Google or YouTube behaviour that was not
  seen with a real account is written down as PROVISIONAL with a "real-account validation" list.
  Never present an assumption as fact.
- **Fail closed.** Provider code only sends requests on an exact allowlist and rejects responses
  it does not understand; missing data is shown as unknown ("—" with a reason), never as zero.
- **Never change production settings or data casually.** Environment variables were set by the
  owner in the dashboards. Data changes on production (like the currency switch) are scripted,
  run as a dry run first and only then for real.
- **Tests guard architecture.** `tests/lint/` fails the build when, for example, UI code does
  metric arithmetic or imports something across a boundary. Fix the code, not the guard.
- **Screenshots are part of review.** UI changes update the baselines in
  `tests/revamp/__screenshots__/` and every changed image is looked at.
- **One branch per feature**, fast-forwarded into `main` once validated (pull requests were used
  for the larger WhatsApp work). Local feature branches were deleted after merging.

## The AI assistant's context

Claude Code kept project notes outside the repo (on the previous owner's machine); everything
important from them is in this handover folder. If you also use Claude Code, it reads
[`AGENTS.md`](../AGENTS.md) / [`CLAUDE.md`](../CLAUDE.md) in the repo root. The main warning
there: **this Next.js version (16) differs from what most models know**; read
`node_modules/next/dist/docs/` before changing Next.js code.

Things the assistant learned to avoid on this project:

- `npx convex codegen` (clashes with the running local backend; `convex dev` regenerates
  `convex/_generated/` itself).
- Running anything that seeds or tests against production.
- Printing environment files, process command lines or credential rows into logs or chats
  (they can contain secrets).
- On Windows, `npx` can mangle JSON arguments: call `node node_modules/convex/bin/main.js …`.
