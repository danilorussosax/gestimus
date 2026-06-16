# Gestimus — AGENTS.md

Multitenant music competition manager. React 19 + Fastify 5 + Drizzle ORM + PostgreSQL 18.

## Setup

- **Node ≥22, PostgreSQL 18** required
- `packages/scoring/` is a `file:` dependency — **build it first** after changes:
  ```
  cd packages/scoring && npm install && npm run build
  ```
- **Never use `localhost`** for API access — tenant is derived from Host header subdomain. Always use `ente1.gestimus.local:5173` (or the dev-proxy). Without a subdomain, `/api/*` returns 400.
- DB bootstrap order (first time): `db:bootstrap` → `db:setup` (push + policies) → `db:seed`

## Project layout

```
server/          — Fastify backend (:4000)
  src/
    routes/      — REST endpoints per entity (large files, up to 1kloc each)
    services/    — session, audit (HMAC), email, crypto, events (outbox), scoring verify, storage
    middleware/  — tenant resolver (subdomain→tenant_id), auth guard, runtime metrics
    db/          — Drizzle schema + RLS policies (policies.sql, 700+ lines)
    realtime/    — SSE hub + LISTEN/NOTIFY bridge
  tests/
    rls/ auth/ crud/ realtime/  — Node test runner, real PG18 required
frontend/        — React 19 + Vite 8 + Tailwind 4 (:5173, proxies /api /auth /uploads → :4000)
packages/scoring — Shared @gestimus/scoring (scoring + tiebreak, single source of truth)
deploy/          — install.sh for IONOS bare-metal provisioning
scripts/         — dev-proxy.sh (nginx+dnsmasq for clean URLs)
docs/            — admin manual, deploy guide, HA Postgres
tests/load/      — autocannon load tests
```

## Essential commands

### Server (`server/`)
| Command | What |
|---------|------|
| `npm run dev` | tsx watch :4000 |
| `npm run lint` | tsc --noEmit (tsconfig.lint.json) |
| `npm test` | All suites (rls + auth + crud + realtime), sequential, real PG |
| `npm run test:rls` | Cross-tenant isolation only |
| `npm run test:auth` | Login/logout/me + TOTP |
| `npm run test:crud` | CRUD + triggers + privacy + calendar + cleanup |
| `npm run test:realtime` | LISTEN/NOTIFY → SSE |
| `npm run db:bootstrap` | Create roles (gestimus_app/gestimus_super) + DB |
| `npm run db:setup` | `drizzle-kit push --force` + `db:policies` (RLS) |
| `npm run db:seed` | Demo data (2 tenants + superadmin) |
| `npm run db:sql:up` | Apply incremental SQL migrations |
| `npm run db:sql:down` | Rollback last migration |
| `npm run db:reset` | `SEED_RESET=1 tsx scripts/seed-dev.ts` — drop + rebuild |

### Frontend (`frontend/`)
| Command | What |
|---------|------|
| `npm run dev` | Vite :5173 |
| `npm run build` | `tsc -b && vite build` |
| `npm run typecheck` | `tsc -b --noEmit` |
| `npm run lint` | ESLint strict-type-checked |
| `npm test` | Vitest (jsdom) |
| `npm run e2e` | Playwright (requires backend + dev server) |

## Architecture notes

- **RLS multitenancy**: tenant_id column + `app_set_tenant()` call per-transaction via `req.dbTx()`. All tenant-aware routes must use `req.dbTx()`, not raw `dbApp`.
- **Super-admin routes** use `dbSuper` directly (bypasses RLS). Platform subdomain is `platform`.
- **Audit**: `writeAudit(tx, req, 'action', {targetType, targetId, payload})` — runs within the business transaction. HMAC-signed, tamper-evident.
- **Events (outbox)**: `publishEvent(tx, {tenantId, type, payload})` in same transaction as business write. Processor runs every 15s with `FOR UPDATE SKIP LOCKED`. At-least-once delivery — handlers must be idempotent.
- **Realtime**: Postgres LISTEN/NOTIFY → SSE. Used for phase state transitions (start/conclude) + tenant cache cross-instance invalidation.
- **Service layer pattern**: Currently only `routes/valutazioni.ts` delegates to `services/valutazioni-service.ts`. All other routes contain business logic inline (fat route pattern).
- **Scoring**: `@gestimus/scoring` is the single source of truth for all scoring/tiebreak logic — runs on both frontend (UI) and server (authoritative verify on phase conclude).
- **Session auth**: HttpOnly cookie with SHA-256 hashed token in DB. Rolling refresh (30d TTL), 60d absolute max. Session cleanup is cron-delegated (not done on hot path).

## Code patterns

- Input validation: `z.object({...}).safeParse(req.body)` → `replyValidationError()` on failure
- DB transactions: `req.dbTx(async (tx) => { ... })` — sets `app.current_tenant` for RLS
- For UPDATE locks used on: fase state transitions, advisory lock on concorso for candidato numbering
- Empty string → null via `z.preprocess(emptyToNull, ...)` (frontend sends `""` for empty selects)
- Fastify plugins export as `export const xRoutes: FastifyPluginAsync = async (app) => { ... }`
- All `.ts` imports use `.js` extension (ESM, `module: "NodeNext"`)
- Error handler: `app.setErrorHandler` catches ZodError → 400, 5xx → Sentry

## CI (GitHub Actions, 8 jobs)

Order: lint-bash → dependency-audit → lint-server → frontend-react (typecheck + lint + test + build) → server-tests → validate-migrations → i18n-coverage → size-audit → e2e

CI smoke tests run against real PG18. E2E maps `ente1.gestimus.local → 127.0.0.1` via /etc/hosts.

## Gotchas

- `Promise.all` for multiple DB queries within a `req.dbTx()` is pointless — single PG connection, queries are serial.
- `emptyToNull` preprocessing is required because the frontend sends empty string `""` instead of `null` for unset fields. Removing it breaks forms.
- Always build `packages/scoring` before running server/frontend typecheck or tests. The `file:` dependency resolves from source, not from `dist/`.
- Codebase is in Italian (comments, errors, variable names, i18n keys). Master i18n locale is `it.json`.
- DB migrations: incremental SQL files in `server/scripts/migrations/YYYY_MM_DD_<descr>.sql`. Drizzle push is used only for initial setup (dev) or fresh bootstrap.

## Documentation

| File | What |
|------|------|
| `ONBOARDING.md` | Full dev setup (env, DB, dev-proxy, demo credentials) |
| `docs/manuale-admin.md` | Admin manual (Italian, also available in-app) |
| `docs/DEPLOY-IONOS.md` | Production deploy guide |
| `server/README.md` | Backend reference (endpoints, RLS, triggers, scoring) |
| `deploy/README.md` | install.sh flags and variables |
