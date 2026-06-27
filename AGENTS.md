# AGENTS.md

## Cursor Cloud specific instructions

FastAI is a single Next.js 15 (App Router) app — an AI social-media content generator. There is no separate backend; API routes live under `app/api/*`. Standard commands are in `package.json` (`dev`, `build`, `lint`, `db:push`, `db:studio`).

Package manager: use **yarn** (`yarn.lock` is authoritative). `npm install` fails with an `ERESOLVE` peer-dependency conflict between `@clerk/nextjs` and the pinned `next@15.0.1`; yarn installs cleanly (only peer-dependency warnings, which are safe to ignore). A stray `package-lock.json` is also committed — ignore the "mixed lockfiles" warning from yarn.

Required env vars (read from `process.env`; Next.js loads `.env.local` in dev). Cloud secrets are injected as env vars, so they work without a `.env.local` file:
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` — **mandatory to render any page**. The app is wrapped in Clerk middleware (`middleware.ts`) + `ClerkProvider`; without a valid publishable key every route returns HTTP 500 ("Missing publishableKey"), and `next build` fails while prerendering.
- `NEXT_PUBLIC_GEMINI_API_KEY` — required for the core "Generate Content" flow (`app/generate/page.tsx`, Gemini `gemini-2.0-flash`).
- `DATABASE_URL` — Neon Postgres connection string (Drizzle ORM). A working Neon URL is already hardcoded in `drizzle.config.js` and the DB already contains the `users`, `generated_content`, `subscriptions` tables. Set `DATABASE_URL` to that same string for the app; `utils/db/dbConfig.jsx` throws at import if it is unset.
- Optional (only for Stripe checkout / webhooks / email, not needed for the core generate flow): `STRIPE_SECRET_KEY`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOKS_SECRET`, `WEBHOOK_SECRET`, `NEXT_PUBLIC_BASE_URL`, `MAILTRAP_API_TOKEN`. Note: the Stripe API routes construct `new Stripe(process.env.STRIPE_SECRET_KEY!)` at module load, so `next build` (which collects route page-data) fails unless `STRIPE_SECRET_KEY` is set to any non-empty value; `next dev` is unaffected because routes compile on demand.

Lint gotcha: `yarn lint` reports many pre-existing errors (unused vars, `no-explicit-any`). This is the repo's current state — `yarn build` uses `next build --no-lint` to bypass them, so a non-zero `yarn lint` exit is expected and not caused by your changes.
