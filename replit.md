# Spark Homes — Field Estimator

A mobile-first PWA repair cost estimator for Spark Homes property walkthroughs. Single HTML file with offline support, 110+ repair items, deal analyzer, photo capture, and Excel export.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server
- `pnpm --filter @workspace/spark-estimator run dev` — run the estimator app
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)
- Spark Estimator: Alpine.js + Tailwind CDN + JSZip + SheetJS (single HTML file)

## Where things live

- `artifacts/spark-estimator/index.html` — entire app (1162 lines, single self-contained file)
- `artifacts/spark-estimator/public/sw.js` — service worker for offline support
- `artifacts/spark-estimator/public/manifest.json` — PWA manifest
- `artifacts/spark-estimator/public/logo.png` — Spark Homes logo
- `artifacts/api-server/` — Express API backend
- `lib/db/` — Drizzle ORM schema

## Architecture decisions

- The estimator is a pure client-side HTML app (Alpine.js) rather than React — intentional for single-file portability and PWA offline caching
- Data is stored in localStorage (`sh_est_v3` key); no server required for estimator
- 110 price items are hardcoded in `PL` constant with item IDs (`ig-01` through `ex-23`)
- 14 fixed groups (SECS) + 4 room types (RT) with per-room groups
- Property templates (Cosmetic Flip, Full Gut, Rental) auto-populate repair items
- Brand color: `#E05820` (Spark orange); dark background `#09090b`

## Product

- **Projects**: Create per-property walkthroughs with bed/bath/living pre-fill, GPS auto-capture, walkthrough timer
- **Estimate**: 110-item checklist across 19+ groups (Interior, Kitchen, Bath, Systems, Exterior)
- **Photos**: Capture, tag, and filter property photos (HVAC, Foundation, etc.)
- **Voice Notes**: Record audio memos directly on the property (no upload, no server)
- **Walkthrough Timer**: Track time spent on each property
- **Deal Analyzer**: 70% Rule calculator with MAO, profit, ROI, and deal rating
- **Risk Flags**: Auto-flags high-cost items and structural-heavy projects
- **Project Comparison**: Side-by-side compare two projects' costs
- **Text Summary**: Copy estimate as SMS-ready text summary
- **Export**: ZIP with Excel estimate + all photos; standalone Materials List
- **Settings**: Global price defaults, JSON backup/export/restore, offline status badge
- **PWA**: Service worker + manifest for full offline use

## User preferences

- Spark Homes brand must be preserved

## Gotchas

- `XLSX.utils.book_append_sheet(wb, ws, 'SheetName')` — the second argument is the sheet object, third is the name (order matters)

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
