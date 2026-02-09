
## Unit and component tests (Vitest)

- Framework: [Vitest](https://vitest.dev)
- React components: [React Testing Library](https://testing-library.com/react)

Scripts:

```bash
npm run test          # run once
npm run test:watch    # watch mode
npm run test:coverage # coverage
```

Vitest configuration lives in `vitest.config.ts` and `vitest.setup.ts`.

## E2E tests (Playwright)

- Framework: [Playwright](https://playwright.dev)
- Tests are under `e2e/`.

Scripts:

```bash
npm run e2e       # run all E2E tests
npm run e2e:ui    # E2E with Playwright UI
npm run e2e:webkit# WebKit-only (Safari style)
```

`playwright.config.ts` is preconfigured:

- `testDir: "./e2e"`
- Parallel tests
- CI-friendly retries and worker settings
- `baseURL: "http://localhost:3000"`
- Projects for Chromium, Firefox, WebKit
- `webServer` that runs `npm run dev` and reuses the server locally

Adjust `baseURL`, `projects`, and retry/worker settings to fit your CI.

## CI (GitHub Actions)

Workflows under `.github/workflows/`:

- `check.yml` – on push/PR:
  - ESLint
  - Prettier check
  - Unit tests (Vitest)
  - Build
- `playwright.yml` – E2E tests (Chromium, Firefox, WebKit).

This gives you a ready-to-use CI pipeline for most projects.

