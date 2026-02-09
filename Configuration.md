
## App & SEO config (lib/config/app-main-meta-data.json)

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

## Environment variables (env.ts + .env)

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

## Health check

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

