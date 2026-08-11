# WorldMonitor — Project Memory

A compact orientation file: what this project is, how the pieces fit, and where to dig deeper.
Operational rules, commands, and governance live in AGENTS.md; system detail in ARCHITECTURE.md;
domain vocabulary in CONCEPTS.md. This file only points and orients.

## What This Is

WorldMonitor is a real-time global intelligence dashboard. A TypeScript SPA aggregates dozens of
external sources — geopolitics, military, finance, cyber, climate, maritime, aviation, and more —
into a unified operational picture: an interactive dual-map (deck.gl + globe.gl) plus a grid of
class-based panels. Data flows through a Vercel Edge API backed by Redis caching and Railway
seeders, with a Tauri desktop shell (Node.js sidecar) and Convex-powered billing/entitlements.

## The System at a Glance

```
Browser / Desktop (Vite + Preact SPA)
  DeckGLMap / GlobeMap + 100+ panels (class-based, extend Panel) + Web Workers (ONNX ML, clustering)
        │  fetch /api/*
Vercel Edge Functions (api/*.js, self-contained bundles)
  proto-derived domain gateways (server/gateway.ts + server/worldmonitor/** handlers, sebuf contract)
  + hand-written operational endpoints (auth, checkout, MCP, bootstrap, health)
        │  cachedFetchJson() — cache-miss coalescing, stampede-protected
Upstash Redis (cache tiers fast/medium/slow/static/daily + seed-meta freshness)
        ▲
Railway: AIS relay (WebSocket), continuous seed loops, RSS proxy  │  Convex: billing, API keys, user state
```

## Repository Map

- `src/` — SPA. `app/` (data-loader, refresh-scheduler), `components/` (186 files), `config/` (variants, panels, layers),
  `services/` (business logic), `workers/` (analysis, ML/ONNX, vector-db), `utils/`, `types/`, `styles/`, `locales/`
- `api/` — Vercel Edge Functions. `_*.js` shared helpers (CORS, rate-limit, API key, relay); `_*.js` **self-contained only** — cannot import from `src/` or `server/`
- `server/` — bundled INTO Edge Functions at deploy. `_shared/` (Redis, rate-limit, LLM), `gateway.ts`, `router.ts`, `worldmonitor/<domain>/` RPC handlers
- `proto/` — sebuf/Protobuf service definitions → `make generate` → `src/generated/` + `docs/api/` OpenAPI
- `shared/` & `data/` — cross-platform JSON configs (markets, RSS domains, static datasets)
- `scripts/` — seeders, build helpers, linters/enforcers, worktree bootstrap
- `src-tauri/` — Tauri 2.x shell + Node.js sidecar (`local-api-server.mjs`)
- `consumer-prices-core/` — Playwright price scrapers (Railway/Docker)
- `workers/` — Cloudflare Worker (edge CORS preflight for api.worldmonitor.app)
- `convex/` — billing/entitlements (Dodo), user state, API keys, broadcast, vector memory
- `tests/` `e2e/` — `node:test` unit/integration + Playwright specs
- `docs/` — Mintlify docs site; `docs/solutions/` documents past problems (YAML frontmatter)
- `docker/` `deploy/` — Railway Docker builds, nginx deployment

Dependency direction (enforced): `types → config → services → components → app → App.ts`

## Core Mental Models (details in CONCEPTS.md)

- **Bootstrap tiers** — cache keys delivered in batches (`fast` for first paint, `slow` soon after, `on-demand` per-consumer). Tier membership is a bandwidth cost paid by every visitor.
- **Seed-owned keys** — written only by seeders/relay; edges read + serve, never write on miss. `seed-meta:<key>` records `fetchedAt`/`recordCount` for health monitoring.
- **On-demand / view keys** — `ON_DEMAND_KEY_NAMES` for opt-in panels (fetched per-key on render); view keys are UI-sized slices of canonical datasets.
- **`cachedFetchJson()`** — shares a single upstream fetch across concurrent misses; cache key MUST include request-varying params.
- **Cache tiers** — fast 5m / medium 10m / slow 30m / static 2h / daily 24h (s-maxage driven).
- **Variants** — `full`, `tech`, `finance`, `commodity`, `happy`, `energy` via `VITE_VARIANT` or hostname; control panels, layers, refresh cadence, theme.
- **Atomic publish** — seeders acquire a Redis lock (SET NX), validate, write key + seed-meta, release.
- **Panels** — extend `Panel`, render via `setContent(html)` (150ms debounced), event delegation on a stable node, resizable spans persisted to localStorage.

## Domain Inventory

Geopolitics/military (conflict, unrest, military-bases/flights/vessels), financial markets (stocks, FX, commodities, crypto, ETFs), cyber (advisories, GPSJAM), maritime (AIS, tankers, portwatch), aviation (delays, flights), climate/weather (wildfires, earthquakes, disease, renewables), consumer-prices, China intel (decision signals, corporate disclosures, logistics), company-monitoring (filings/insight), humanitarian (giving, isolation, happiness), plus cross-cutting intelligence (correlation, news clustering, alerts/notifications, semantic search). Source trees: `server/worldmonitor/<domain>/`, `api/<domain>/`, `src/services/<domain>/`.

## Work Here

- `npm run dev` (full variant); `dev:tech|finance|commodity|happy|energy` for subsets
- `npm run typecheck` / `typecheck:api`; `test:data`, `test:sidecar`, `test:e2e`
- `npm run worktree:bootstrap` for fresh worktrees (links env, `npm ci` with tmp cache)
- Self-hosted deployment on this box: `docker compose up -d --build`, then `./scripts/run-seeders.sh`
  to fill the data keys (details: Self-Hosted section below)
- Heavy checks (typechecks, edge-bundle, test:data) run **sequentially** — parallel runs OOM
- A pre-push hook gates every push (Unicode, version sync, lint, edge esbuild check, tests)
- The MCP `code-review-graph` holds a 48k-node knowledge graph — use graph tools before grep/read (see AGENTS.md)

## Self-Hosted (Home Lab) Deployment

The Docker Compose stack is the live deployment on this box, not just a dev tool:

- **HARDENED compose** (`docker-compose.yml`): read-only rootfs with `/tmp` tmpfs, `cap_drop: ALL`
  (least-privilege per-container `cap_add`: redis → CHOWN/SETUID/SETGID; redis-rest →
  NET_BIND_SERVICE), `no-new-privileges`, `pids_limit`. Empirically verified to boot every
  service. Build once, then `docker compose up -d`.
- **Exposure knobs** live in `.env`: `WM_BIND_IP` (default `127.0.0.1` — loopback-only until you
  opt into the LAN) + `WM_PORT`. **This box runs the dashboard at `http://10.1.10.10:3010`**
  (bound to the LAN interface `enp6s18`; port moved off `3000` because the `dockhand` container
  owns it). The dashboard has no auth wall of its own — LAN-only binding is the exposure surface.
- **FIVE required secrets** (compose fail-closed via `:?` guards): `REDIS_PASSWORD`,
  `REDIS_TOKEN`, `RELAY_SHARED_SECRET`, `WM_SESSION_SECRET`, `WORLDMONITOR_SEED_REFRESH_KEY`.
  The relay refuses to boot without the shared secret; the app presents it on every
  `x-relay-key` request — wire the SAME relay secret into both the `worldmonitor` and
  `ais-relay` services. `WM_SESSION_SECRET` signs the browser session (without it `POST
  /api/wm-session` 503s and gated RPC panels — risk scores / CII / strategic risk — go
  UNAVAILABLE). `WORLDMONITOR_SEED_REFRESH_KEY` authenticates the resilience-ranking refresh and
  must match in `.env` AND the `worldmonitor` container env. Generate each with
  `openssl rand -hex 32`. Keep any `#`-containing dotenv values unquoted but verify they survive
  compose parsing (they do).
- **Data fills via host-side seeders**: `./scripts/run-seeders.sh` writes the seed-owned keys the
  dashboard reads (it auto-sources `REDIS_TOKEN` from `.env` and targets the REST proxy on
  `127.0.0.1:8079`). The seeders run ON THE HOST and need its node_modules installed
  (`npm ci`) — without it the AI/risk seeders crash with `ERR_MODULE_NOT_FOUND` and the AI /
  risk panels stay UNAVAILABLE. After deps: `seed-correlation`, `seed-insights`,
  `seed-forecasts` (LLM narratives via local Ollama), `seed-military-cii`, `seed-cross-source-signals`,
  `seed-resilience-static` + `seed-resilience-scores` bring the AI panels live. The relay also
  inline-seeds markets/military/corridor/spending on its own cadence. `/api/health` reporting
  `UNHEALTHY`/`EMPTY` is normal until seeders populate keys.
- **AI panels verified LIVE on this box** (headless Chromium against 10.1.10.10:3010): AI
  INSIGHTS (LIVE), AI FORECASTS (LIVE · 6), THREAT TIMELINE (LIVE), COUNTRY INSTABILITY (CACHED ·
  196), STRATEGIC RISK OVERVIEW (CACHED), NEWS (93), WEBCAMS (23); zero empty/loading panels.
- **LLM is local-first and free-by-default**: Ollama on the LAN (`OLLAMA_API_URL=http://10.1.10.10:11434`,
  `OLLAMA_MODEL=llama3.1:8b`). MUST use a NON-reasoning instruct model: the app sends
  `think:false` on utility/classify calls and the qwen3 models ignore it — they spend every
  token reasoning and return empty content (finish_reason `length`), which silently falls back
  to cloud. llama3.1:8b is verified; gemma3:12b / gpt-oss:20b are candidate alternatives.
  Provider chain order is `ollama → groq → openrouter` (Free tiers
  first; OpenRouter is the `$5`-capped last resort). The order is defined in FIVE places —
  keep them in sync when reordering: `server/_shared/llm.ts` (`PROVIDER_CHAIN`),
  `scripts/ais-relay.cjs` (`CLASSIFY_LLM_PROVIDERS`), `scripts/seed-insights.mjs` (`LLM_PROVIDERS`),
  `scripts/seed-forecasts.mjs` (`FORECAST_LLM_PROVIDERS` + `MARKET_IMPLICATIONS_DEFAULT_PROVIDER_ORDER`),
  `scripts/lib/llm-chain.cjs`. The relay runscript (`ais-relay.cjs`) and the app handlers are baked
  into images, so order changes require `docker compose build` + recreate to take effect live,
  while host-side seeders pick them up immediately.
- **Known/benign log noise**: Reddit `403` (policy-blocked without ScrapeCreators or a pre-2026
  Reddit app); OREF curl `-x http://` proxy-syntax error when no proxy is configured (Israel siren
  history only); `[rate-limit] EVAL rejected → fixed-window fallback` is normal on the REST proxy.

## Where to Go Deeper

| Topic | Source |
|---|---|
| Ops rules, commands, pre-push, worktree bootstrap | `AGENTS.md` |
| System architecture, deployment topology, pipeline | `ARCHITECTURE.md` |
| Domain vocabulary (bootstrap tiers, seed-owned keys, levers) | `CONCEPTS.md` |
| Data sources, endpoints, past solutions | `docs/` (`docs/data-sources.mdx`, `docs/adding-endpoints.mdx`, `docs/solutions/`) |
| Design "why" | `docs/architecture.mdx` |