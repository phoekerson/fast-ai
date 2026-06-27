# AGENTS.md

## Cursor Cloud specific instructions

### What this is
`thread-ai` ("FastAI") is a single **Next.js 15 / React 19** app (App Router). It is an AI social-media content generator: users sign in (Clerk), spend points, and generate Twitter/Instagram/LinkedIn content via Google Gemini. Data is stored in Postgres (Neon) via Drizzle ORM; payments use Stripe.

### Package manager: use `yarn`, not `npm`
`npm install` fails with an `ERESOLVE` peer-dependency conflict (`next@15.0.1` vs newer `@clerk/nextjs`). Install with `yarn install` (the dependency-refresh update script already does this). Both `yarn.lock` and `package-lock.json` are committed; ignore the latter.

### Required environment variables
The app and middleware (Clerk) run on every route, so missing keys cause HTTP 500 on all pages. Provide these via the Secrets panel (Next.js reads `process.env`, so no `.env.local` is required when secrets are injected):

- `DATABASE_URL` — Postgres/Neon connection string. A working value is committed in `drizzle.config.js` and can be reused.
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` — required for auth/middleware; without them every route 500s ("Missing publishableKey").
- `NEXT_PUBLIC_GEMINI_API_KEY` — required for the core "generate content" feature (called client-side).
- Optional: `STRIPE_SECRET_KEY`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOKS_SECRET`, `NEXT_PUBLIC_BASE_URL` (pricing/checkout), `WEBHOOK_SECRET` (Clerk→DB sync via Svix), `MAILTRAP_API_TOKEN` (welcome emails). Free tier (50 points) works without Stripe.

### Run / build / lint (commands live in `package.json`)
- Dev (primary): `yarn dev` → http://localhost:3000. Boots without keys, but pages 500 until Clerk keys are set. Dev compiles routes on-demand, so the Stripe-only build issue below does not block dev.
- Build: `yarn build` runs `next build --no-lint`. It requires `STRIPE_SECRET_KEY` (the `/api/create-checkout-session` route constructs `new Stripe(...)` at module load) **and** `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (pages are prerendered). Without these the build errors during "Collecting page data" / prerender.
- Lint: `yarn lint` runs and currently reports several **pre-existing** lint errors (unused vars, `any`, etc.). These do not block dev or build (build uses `--no-lint`); do not treat them as environment breakage.

### DB schema
Apply schema with `yarn db:push` (drizzle-kit). `drizzle.config.js` has a hardcoded Neon URL used only by `db:push`/`db:studio`.
