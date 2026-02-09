
This boilerplate is organized to keep **configuration, infrastructure, and app code** clearly separated, while staying close to the Next.js 15 App Router conventions.

## Top-level layout

```txt
.
├── app/                 # App Router (pages, layouts, API routes)
├── components/          # UI + layout components
├── lib/                 # Config, auth, i18n, utilities
├── locales/             # Translation JSON files
├── public/              # Static assets
├── e2e/                 # Playwright E2E tests
├── .github/workflows/   # CI pipelines
└── ...                  # Config (tsconfig, eslint, prettier, vitest, etc.)
```

## app/

```txt
app/
  (protected)/          # Authenticated area
    @admin/            # Admin-only views
      dashboard/
    @user/             # User dashboard views
      dashboard/
    layout.tsx         # Chooses admin vs user view based on role

  api/
    auth/[...nextauth]/# NextAuth.js API routes
    health/            # Health check endpoint

  auth/login/          # Login page
  unauthorized/        # 403-style page

  layout.tsx           # Root layout (theme, i18n, providers, SEO)
  page.tsx             # Landing / marketing page
  error.tsx            # Global error boundary
  not-found.tsx        # 404
  manifest.ts          # PWA manifest from config
  robots.ts            # robots.txt from config
  sitemap.ts           # Dynamic sitemap from config
```

## components/

```txt
components/
  ui/                  # shadcn/ui primitives (button, card, input, etc.)
  layout/              # Header, sidebar, client layout, theme toggle
  common/              # Head manager, loading screen, shared pieces
  language-switcher.tsx
  theme-provider.tsx
  ...
```

## lib/

```txt
lib/
  auth/                # NextAuth options, auth context, session provider, types
  config/              # app-main-meta-data.json + site.ts
  i18n/                # get-translations, context, hooks, types
  env.ts               # Zod-based env validation
  schemas.ts           # Example Zod schemas for API responses
  utils.ts             # General helpers (+ tests)
```

## locales/

```txt
locales/
  en.json
  bn.json
  ar.json
```

Each file mirrors the same nested structure (`common`, `navigation`, etc.), enabling:

- Type-safe keys (via `TranslationKeys` in `lib/i18n/types.ts`)
- RTL support (configured in `app-main-meta-data.json`)

To add another language:

1. Add locale metadata to `lib/config/app-main-meta-data.json`.
2. Create `locales/<code>.json`.
3. Wire it into `lib/i18n/get-translations.ts`.

## Testing & CI layout

```txt
e2e/                    # Playwright E2E tests
vitest.config.ts        # Vitest configuration
vitest.setup.ts         # Test environment setup
playwright.config.ts    # Multi-browser E2E configuration

.github/workflows/
  check.yml             # Lint, format, test, build
  playwright.yml        # E2E on CI
```

## Why this design

- One config file (`app-main-meta-data.json`) drives SEO, languages, and branding.
- Parallel routes make RBAC predictable and discoverable (folders, not `if` trees).
- Shared providers (auth, language, theme) are only set up once at the root.
- Clear folders for config, infra, and UI reduce cognitive load when you onboard or scale the project.

