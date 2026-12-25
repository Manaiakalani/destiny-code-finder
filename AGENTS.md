# AGENTS.md

## What this is

Destiny 2 Code Vault: a privacy-focused Destiny 2 emblem code finder. React 19 + TypeScript + Vite 8 SPA (SWC plugin, Tailwind 4, react-router). Node >= 18; CI uses Node 22.

## Commands

```bash
npm install
npm run dev            # dev server on http://localhost:8080
npm run build          # vite build
npm run lint           # eslint .
npm run typecheck      # tsc -b --force (app + tests)
npm run verify:catalogue  # catalogue ↔ public/data/emblems.json parity check
npm run audit:ci       # fail on untriaged production npm audit advisories
npm run test:e2e       # Playwright (Chromium only) — run `npm run build` first
```

There is no unit test suite; `tests/e2e/` (Playwright) is the only test layer, served from `dist` via `vite preview`, so build before running it. First run: `npx playwright install --with-deps chromium`.

Full pre-PR parity with CI: `npm run lint && npm run typecheck && npm run verify:catalogue && npm run build`.

## CI / Deploy

- `.github/workflows/ci.yml` (PRs): lint, typecheck, verify:catalogue, audit:ci, build, Playwright e2e.
- `deploy.yml` (push to `main`): same checks, then deploys to **GitHub Pages** (project site; Playwright base URL includes `/destiny-code-finder/`).
- `discover-codes.yml`: weekly scheduled code discovery report.
- Docker (`Dockerfile`, `docker-compose.yml`): unprivileged nginx on 8080; compose has a `--profile dev` hot-reload service.

## Architecture & pitfalls

- Catalogue lives in `src/services/codeScraperService.ts`; the emblem database is `public/data/emblems.json` (large generated JSON) with cached images in `public/emblems/`. Keep catalogue and database in parity — `verify:catalogue` enforces this and CI runs it.
- **Codes can only be redeemed once per Destiny account.** Never add a code without hand-verifying it against Bungie; `discover:codes` only reports candidates, it never edits the catalogue.
- Playwright storage specs drive localStorage across page lifecycles and run serially (`fullyParallel: false`); past regressions there destroyed user-saved codes — treat the rescue/migration/quarantine paths as load-bearing.
- Emblem data/images are refreshed by scripts (`scrape:emblems`, `download:emblems`), not committed manually.

## Secrets / env

None needed to run the app. Optional, script-only (read from the process env): `BUNGIE_API_KEY` (emblem scraping), `REDDIT_CLIENT_ID` + `REDDIT_CLIENT_SECRET` (enables the Reddit source in `discover:codes`; Reddit rejects anonymous requests). No secrets in code or CI.
