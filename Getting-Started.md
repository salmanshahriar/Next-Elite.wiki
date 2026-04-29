## What this boilerplate gives you

- Next.js 16 (App Router, Server Components by default)
- TypeScript (strict)
- Tailwind CSS v4 + shadcn/ui
- Dark mode (system / light / dark) via built-in `ThemeProvider` (no `next-themes`)
- BetterAuth (email/password, optional Google OAuth) with optional Upstash Redis session store
- RBAC (User/Admin) with role-based routing via parallel routes (`@user` / `@admin`) under `(protected)`
- Central JSON config for app metadata + SEO + languages: `src/features/site/site.config.json` (drives metadata, sitemap, robots, manifest)
- Type-safe i18n with RTL support via `next-intl` using **cookie-based locale** (no URL prefix). Locales included: `en`, `bn`, `ar`, `fr`, `es`, `zh` (Simplified)
- Vitest + React Testing Library
- Playwright E2E
- GitHub Actions (typecheck, lint, tests, build, E2E)
- Infra-friendly health check endpoint: `GET /api/health`

## When to use it

Best for:

- SaaS apps that consume an external API (REST/GraphQL/BFF)
- Apps with multiple roles (admin/user dashboards) and protected routing
- International apps (especially RTL)
- Teams that want strong DX + quality gates from day one

Less ideal for:

- Simple landing pages
- Projects that need a database/ORM baked into the starter
- Apps with highly custom auth that won’t fit BetterAuth’s model

## Links

- Live demo: `https://nextjs-elite-boilerplate.vercel.app/`
- Repo: `https://github.com/salmanshahriar/Nextjs-Elite-Boilerplate`

## Prerequisites

- Node.js **20.9** or later
- npm / yarn / pnpm / bun

## Installation

```bash
git clone https://github.com/salmanshahriar/Nextjs-Elite-Boilerplate.git
cd Nextjs-Elite-Boilerplate

npm install
# or: yarn / pnpm / bun
```

## Running locally

```bash
cp .env.example .env
npm run dev
```

Then open `http://localhost:3000`.

## First-time setup

### 1) Environment file

Copy:

```bash
cp .env.example .env
```

Common vars (see `.env.example` for the full list):

- `BETTER_AUTH_SECRET` (required in production; keep it \(>= 32 chars\))
- `BETTER_AUTH_URL` (optional; can be derived on Vercel)
- `AUTH_ADMIN_EMAILS` (comma-separated admin emails)
- `NEXT_PUBLIC_DEMO_MODE=true|false` (opt-in demo panel on the login page)
- Optional Upstash (if you want Redis-backed sessions):
  - `UPSTASH_REDIS_REST_URL`
  - `UPSTASH_REDIS_REST_TOKEN`
- Optional Google OAuth (if enabled in your BetterAuth config):
  - `GOOGLE_CLIENT_ID`
  - `GOOGLE_CLIENT_SECRET`

### 2) Main app config (app + SEO + i18n)

Edit:

- `src/features/site/site.config.json`

This one file drives:

- App name/branding
- SEO metadata (Open Graph, Twitter, JSON-LD)
- Supported locales (including RTL)
- sitemap / robots.txt / manifest

## Useful scripts

```bash
npm run dev            # dev server
npm run build          # production build
npm run start          # run production build

npm run lint           # ESLint
npm run lint:fix       # ESLint + fix

npm run test           # Vitest
npm run test:watch     # Vitest watch
npm run test:coverage  # Vitest coverage

npm run e2e            # Playwright E2E
npm run e2e:ui         # Playwright E2E UI

npm run prettier       # Prettier check
npm run prettier:fix   # Prettier write
```

---

## Configuration

### App & SEO config (`src/features/site/site.config.json`)

Central JSON config controls:

- App name, description, social meta
- SEO defaults (Open Graph / Twitter / JSON-LD)
- Supported locales + RTL
- Manifest settings
- Sitemap/robots inputs

Used by:

- `src/app/layout.tsx` (metadata)
- `src/app/sitemap.ts`
- `src/app/robots.ts`
- `src/app/manifest.ts`

### Environment variables (`.env`)

`.env.example` documents the recommended set. Copy it to `.env` and fill in values.

### Health check

Endpoint: `GET /api/health`

Implementation: `src/app/api/health/route.ts`

```ts
export async function GET() {
  return Response.json({ status: "ok" });
}
```

### Auth & RBAC overview

Auth is handled by **BetterAuth** (API-driven). After sign-in, users are routed to `/dashboard`.

- Login route: `src/app/(auth)/login/page.tsx`
- Protected routes: `src/app/(protected)/...`

RBAC routing is implemented using **parallel routes** under `(protected)`:

```txt
src/app/
  (protected)/
    @admin/
      dashboard/
    @user/
      dashboard/
    layout.tsx
```

`src/app/(protected)/layout.tsx` chooses which slot to render based on the current user’s permissions/role.

To add another role (e.g. `moderator`):

1. Create a new parallel route:

```bash
mkdir -p src/app/(protected)/@moderator/dashboard
```

2. Add pages under that folder.
3. Extend your role/permission mapping (RBAC) and update the protected layout slot selection accordingly.