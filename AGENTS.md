# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Swipe is a single-page React (TypeScript) credit card tracker app. There is no backend — all data is stored in browser localStorage via Zustand stores. The app uses Vite as the build tool and dev server.

### Services

| Service | Command | Port | Notes |
|---------|---------|------|-------|
| Vite dev server | `npm run dev` | 3000 | Only service needed; serves the SPA at `http://localhost:3000` |

### Development commands

See `package.json` `scripts` for the canonical list:

- **Dev server:** `npm run dev` (runs Vite on port 3000)
- **Production build:** `npm run build` (Vite build)
- **Preview production build:** `npm run preview`

### Gotchas

- `clsx` and `tailwind-merge` are runtime dependencies used in `src/lib/utils.ts` but were missing from the original `package.json`. They have been added; ensure `npm install` is run so they are present.
- The codebase has pre-existing TypeScript strict-mode errors (unused imports, missing store properties, Framer Motion type mismatches). These do **not** block Vite dev or production builds — Vite transpiles without strict TS checking. Do not be alarmed by `tsc --noEmit` failures; the app still builds and runs fine.
- No ESLint or Prettier config exists in the repo. There is no lint script.
- No automated test framework is configured (no Jest, Vitest, etc.). Manual browser testing is the primary validation method.
- The Google Drive Sync feature requires OAuth credentials (`@react-oauth/google`). It is optional and the app works fully without it.
