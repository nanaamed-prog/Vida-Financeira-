# Vida Financeira

Personal-finance education and budgeting app (pt-BR). React 19 + Vite 6 + Tailwind v4 SPA, an
optional Express server (`server.ts`) that proxies Gemini, and a thin Android WebView shell (`android/`)
that loads the GitHub Pages build.

## Commands

Package manager is **bun** (`bun.lock`, CI uses `bun install --frozen-lockfile`). Don't add npm/yarn lockfiles.

```bash
bun install --frozen-lockfile
bun run dev          # tsx server.ts → Express + Vite middleware on http://localhost:3000
bun run lint         # tsc --noEmit — the only static check; run before every commit
bunx vite build      # static build to dist/ (exactly what CI deploys to GitHub Pages)
bun run build        # vite build + bundle server.ts → dist/server.cjs
bun run start        # node dist/server.cjs (production server, serves dist/)
bun run android:apk  # cd android && ./gradlew assembleRelease (needs ANDROID_HOME + JDK 17)
```

**There is no test suite.** Verify changes with `bun run lint` + `bunx vite build`, and for UI changes
run the app (`bun run dev`) and check it in a browser at a phone-sized viewport.

## Layout

- `src/App.tsx` — tab routing (`BottomNav` `TabType`) and all modal open/close state.
- `src/views/` — one file per tab: Home, Money, Learn, GoalsAndSimulators, AiAdvisor.
- `src/components/modals/` — form modals (transaction, debt, goal, budget, diagnostic…).
- `src/context/FinancialContext.tsx` — single source of app state + actions (`useFinancial()`),
  persisted to `localStorage` under keys prefixed `vida_financeira_state_v2_*`.
- `src/data/initialData.ts` — seed data, academy tracks, financial levels, 365-day challenge.
- `src/types.ts` — shared types. `src/lib/localAdvisor.ts` — offline rule-based advisor (also used
  by the server as fallback).
- `server.ts` — `/api/health`, `/api/ai/advisor` (Gemini; falls back to local engine if no
  `GEMINI_API_KEY` or on error). CORS is open so the static/Android build can call it.
- `scripts/legacyCss.ts` — Vite plugin that downgrades Tailwind v4 CSS for old WebViews.
- `public/sw.js` — service worker (network-first HTML, cache-first `/assets/`).

## Code style

- TypeScript + React function components, named exports (`export function HomeView…`), props
  interfaces named `<Component>Props`.
- 2-space indent, single quotes, semicolons, trailing commas (match surrounding code; no formatter
  is configured).
- Styling is Tailwind utility classes inline; icons from `lucide-react`; animation via `motion`.
- All user-facing text, AI prompts and code comments are **Portuguese (pt-BR)**. Currency is BRL
  (`R$`), formatted pt-BR.
- State changes go through `FinancialContext` actions, not local copies of shared data.

## Constraints that are easy to break

- **Old Android support (Android 5+, WebView/Chrome ~61).** Keep `base: './'` in `vite.config.ts`
  (relative paths are required for GitHub Pages subfolder + Android). Don't remove
  `@vitejs/plugin-legacy` or `legacyCss()`. Avoid CSS/JS that `legacyCss.ts` can't transform; if a new
  modern CSS feature breaks old WebViews, extend that plugin.
- **localStorage keys/shape** are users' saved data. Don't rename keys or change stored shapes without a
  migration (bump the `_v2` suffix only with a migration path).
- **Service worker cache**: bump `CACHE` in `public/sw.js` if caching behaviour changes.
- `vite.config.ts` HMR/watch block is for AI Studio (`DISABLE_HMR`) — leave it.
- Gemini model id lives in `server.ts`; the static build reaches the server only if `VITE_API_URL` is set.

## Deploy / CI

- Push to `main` → `.github/workflows/deploy-web.yml` builds and publishes `dist/` to the `gh-pages`
  branch → the Android app picks it up on next launch (no reinstall). Skipped for `android/**` and `*.md`.
- Changes under `android/**` → `android.yml` builds a signed APK and creates a GitHub Release. Only then do
  users need to reinstall. Never commit `*.jks`/keystores or `.env` files.
- Details: `ANDROID.md`.

## Git

- Commit messages: Conventional-Commits prefix + Portuguese description, e.g.
  `feat: adiciona simulador de aposentadoria`, `fix: …`, `ci: …`.
