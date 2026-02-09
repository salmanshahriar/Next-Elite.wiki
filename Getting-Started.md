
## Prerequisites

- Node.js 18.17 or later
- npm, yarn, pnpm, or bun

## Installation

```bash
git clone https://github.com/salmanshahriar/nextjs-boilerplate-production-ready.git
cd nextjs-boilerplate-production-ready

npm install
# or: yarn / pnpm / bun
```

## Running locally

```bash
npm run dev
```

Then open `http://localhost:3000`.

## First-time setup

1. **Environment file**

   ```bash
   cp .env.example .env
   ```

   Update:

   - `NEXT_PUBLIC_APP_URL`
   - `NEXTAUTH_URL`, `NEXTAUTH_SECRET`
   - `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`
   - `NEXT_PUBLIC_GOOGLE_AUTH_ENABLED=true`
   - `AUTH_ADMIN_EMAILS` (comma-separated admin emails)

2. **Main app config**

   Edit `lib/config/app-main-meta-data.json`:

   - App name, tagline, description
   - Domain and canonical path
   - Languages and locales (including RTL)
   - Organization, social links, images, icons, theme

   This one file drives:

   - SEO metadata
   - sitemap
   - robots.txt
   - manifest
   - i18n locale list

## Useful scripts

```bash
npm run dev           # dev server
npm run build         # production build
npm run start         # run production build

npm run lint          # ESLint
npm run lint:fix      # ESLint + fix

npm run test          # Vitest
npm run test:watch    # Vitest watch
npm run test:coverage # Vitest coverage

npm run e2e           # Playwright E2E
npm run e2e:ui        # Playwright E2E UI
npm run e2e:webkit    # WebKit-only E2E

npm run prettier      # Prettier check
npm run prettier:fix  # Prettier write
```

---

## Configuration

### App & SEO config (`lib/config/app-main-meta-data.json`)

Single JSON file that controls:

- App name, title, description, tagline
- Domain, canonical path, category, audience
- Keywords and feature list
- Languages (supported/default, locale metadata, RTL)
- Organization + contact info
- Social links
- Images and icons
- Theme colors
- Pricing metadata
- Manifest path

This config is read in `lib/config/site.ts` and used by:

- `app/layout.tsx` (metadata, Open Graph, Twitter, icons, theme-color)
- `app/sitemap.ts`
- `app/robots.ts`
- `app/manifest.ts`
- i18n locale list

To add a language:

1. Add a new entry in `languages.supported` and `languages.locales` in `app-main-meta-data.json`.
2. Create `locales/<code>.json` with the same structure as `locales/en.json`.
3. Import it in `lib/i18n/get-translations.ts` and add to the `translations` object.
4. If using strict keys, update `TranslationKeys` in `lib/i18n/types.ts`.

### Environment variables (`env.ts` + `.env`)

`.env.example` documents required vars. Copy it to `.env` and fill in values.

`lib/env.ts` validates critical env variables using Zod:

```ts
import { z } from "zod";

const envSchema = z.object({
  NEXTAUTH_SECRET: z.string(),
  NEXTAUTH_URL: z.string().url(),
  GOOGLE_CLIENT_ID: z.string(),
  GOOGLE_CLIENT_SECRET: z.string(),
});

export const env = envSchema.parse(process.env);
```

Use `env` instead of `process.env` directly in auth/config code to fail fast when env is misconfigured.

### Health check

Endpoint: `GET /api/health`

Implementation: `app/api/health/route.ts`

```ts
export async function GET() {
  return Response.json({ status: "ok" });
}
```

You can validate this response shape with the Zod schema in `lib/schemas.ts`:

```ts
import { z } from "zod";

export const healthResponseSchema = z.object({
  status: z.literal("ok"),
});

export type HealthResponse = z.infer<typeof healthResponseSchema>;
```

### Auth & RBAC overview

Auth is handled by **NextAuth.js** with optional Google OAuth and role-based access built into the routing layer.

- Sign-in page: `app/auth/login/page.tsx`
- Unauthorized page: `app/unauthorized/page.tsx`
- After sign-in, users are redirected to `/dashboard`.

Auth-related env vars:

- `NEXTAUTH_URL`
- `NEXTAUTH_SECRET`
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `NEXT_PUBLIC_GOOGLE_AUTH_ENABLED`
- `AUTH_ADMIN_EMAILS` (comma-separated admin emails)

RBAC is implemented using **parallel routes** under `app/(protected)`:

```txt
app/
  (protected)/
    @admin/
      dashboard/
    @user/
      dashboard/
    layout.tsx
```

`app/(protected)/layout.tsx` reads the current user role from the auth context and chooses the correct segment:

- `@admin` for admin role
- `@user` for regular users

To add another role (e.g. `moderator`):

1. Create a new parallel route:

   ```bash
   mkdir -p app/(protected)/@moderator/dashboard
   ```

2. Add pages under that folder.
3. Extend the role logic in the protected layout to render `@moderator` when the user’s role matches.

