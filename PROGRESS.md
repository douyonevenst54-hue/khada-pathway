# Progress log

## 2026-12-07: Audit + TODO.md, and item 1: patch Next.js security advisories

**Audit baseline (before changes)**
- `npm ci`: OK. `npm audit`: 4 vulnerabilities (1 critical: `next` 16.0.0–16.4.4, including unauthenticated RCE in Image Optimization and `use cache`, cache poisoning and SSRF; high: `sharp`, `source-map-js`, `zod`).
- `npx tsc --noEmit`: passes. `next build` (with placeholder `DATABASE_URL`): passes.
- `npm run lint`: **fails**. `next lint` no longer exists in Next 16 (TODO item 2).
- Tests: none exist (TODO item 3).

**Done**
- Bumped `next` to `^16.5.0` in `package.json` and ran `npm audit fix` (non-breaking) so the lockfile resolves `next@16.5.0`, `sharp@0.35.6` and `source-map-js@1.3.0`. I checked the bundled docs (`node_modules/next/dist/docs/`) for 16.4/16.5 changes. The only ones are additive (new `Link` prefetch values, `next dev` syncing the agent-rules block), so no code changes were needed.

**Verification**
- `npm audit`: down from 4 vulnerabilities (1 critical) to 1 high (`zod`, which needs a breaking v4 upgrade; that's TODO item 9).
- `DATABASE_URL=postgresql://u:p@localhost:5432/db npx tsc --noEmit`: passes.
- `DATABASE_URL=... npm run build`: passes and builds all 17 routes. `prisma migrate deploy` is skipped because there is no database, as the script intends.
- No automated tests exist yet, so none were run.

**Left open / questions for the owner**
- Rate limiting (TODO item 5): which store should back a per-IP limit? Upstash Redis (Vercel KV), a Postgres table in the existing Neon DB, or Vercel Firewall rate-limit rules (no code)? And what limits: for example 5 letters/IP/hour and 3 login emails/address/hour?
- Magic-link verification is a `GET` (`/api/auth/verify?token=...`). Corporate mail scanners (for example Outlook Safe Links) can open the link first and burn the one-time token. Should verification move to a confirm page with a POST button? It's a product decision, so it isn't on the TODO yet.
- `PATCH /api/sessions/[id]`, `/plan/[id]` and `POST /api/reminders` are intentionally unauthenticated: the unguessable id works as the person's key. Please confirm this is the intended model.

## 2026-12-08 — Item 2: fix `npm run lint`

**What changed**
- Added `eslint@^9` and `eslint-config-next@^16.5.0` (matches `next`) as dev deps, a flat `eslint.config.mjs` using `eslint-config-next/core-web-vitals` + `eslint-config-next/typescript` (per `node_modules/next/dist/docs/app/api-reference/config/eslint.md`), and switched the script to `eslint .`. ESLint 9 rather than 10 because some bundled plugins don't list 10 as a peer yet.
- Fixed the 4 errors the new config found (no rules disabled):
  - `app/navigator/login.tsx`: escaped two apostrophes (`react/no-unescaped-entities`).
  - `app/navigator/page.tsx`: the letters-table fallback no longer reassigns a `let` inside `.catch`; it catches to `null` and derives `lettersReady` from that (`react-hooks/immutability`). Same behaviour.
  - `app/plan/[id]/plan.tsx`: `origin` and `canShare` now come from `useSyncExternalStore` (server snapshot `""`/`false`) instead of `setState` in a `useEffect` (`react-hooks/set-state-in-effect`). Same SSR/hydration behaviour, without the extra render.

**Verification**
- `npm ci` then `npm i -D eslint@^9 eslint-config-next@16.5.0`: OK.
- `npm run lint`: 0 errors, 4 warnings (left as is, out of scope: unused `_z` in `app/api/sessions/route.ts` and `_plan` in `app/pathway/[id]/page.tsx`, `<img>` in `app/eksplike-let/explainer.tsx` for a local upload preview, custom font `<link>` in `app/layout.tsx`).
- `DATABASE_URL=… npx tsc --noEmit`: passes.
- `DATABASE_URL=… npm run build`: passes, all routes built (`prisma migrate deploy` skipped, no DB).
- No tests exist yet (TODO item 3).
- `npm audit`: still 1 high (`zod`, TODO item 9); the new dev deps added none.

**Open questions for the owner**
- Should lint run in CI and fail on warnings? Today the 4 warnings above don't fail `npm run lint`.
