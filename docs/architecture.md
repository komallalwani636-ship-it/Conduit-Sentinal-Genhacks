# Architecture — Conduit Sentinel

**Project:** Conduit Sentinel — Intelligent Agricultural Water & Environmental Monitoring
**Station:** JKUAT Conduit station, Juja, Kiambu County, Kenya (`-1.0982°, 37.0144°`, display timezone `Africa/Nairobi`)
**Diagram:** [`docs/architecture.svg`](architecture.svg)

This document describes only components that exist in this repository. Scope and fallback behaviour of each layer are stated explicitly so reviewers can distinguish live telemetry from labelled surrogate, demo, or simulated data.

## 1. System overview

```
Conduit portal (JHUB Africa)      Open-Meteo (forecast + ERA5)      NASA POWER (daily climatology)
        │                                  │                                │
        └──────────────┬───────────────────┴────────────────────────────────┘
                       ▼
             src/ingest/* (collectors, retry, dedup)
                       ▼
             data/bronze/*.parquet          ← raw, append-only, never overwritten
                       ▼
             src/processing/qc.py            ← six-tier flagging, dual-gauge cross-check
                       ▼
             data/silver/*.parquet          ← QC-flagged observations
                       ▼
             src/processing/features.py      ← rolling features, Open-Meteo join, bias correction
                       ▼
             data/gold/features.parquet     ← model-ready features
                       ▼
   ┌─────────────────────────────────────────────────────────────────────────────┐
   │ src/models/*  M1 rain risk · M2 anomaly · M3 radiation · M4 ET₀ · M5 heat │
   └─────────────────────────────────────────────────────────────────────────────┘
                       ▼
             src/decision/rules.py           ← threshold engine → Advisory objects with evidence
                       ▼
             src/api/main.py (FastAPI)  ←── src/llm/explainer.py (Ask Sentinel, tools-first)
                       ▼                              ▼
             src/alerts/telegram.py        web/ (React + Vite dashboard)
```

## 2. Components

| Layer | Location | Responsibility | Fallback behaviour |
| :--- | :--- | :--- | :--- |
| Ingestion | `src/ingest/conduit.py`, `openmeteo.py`, `nasa_power.py`, `http_retry.py`, `scheduler.py` | Collect station telemetry and open climate data; deduplicate; write Bronze Parquet | Without `CONDUIT_EMAIL`/`CONDUIT_PASSWORD`, `CONDUIT_DEMO=1` yields labelled `demo_climatology` records; collection failures are surfaced as `CollectionResult.errors` |
| Batch pipeline | `src/pipeline.py` | Bronze → Silver → Gold batch job (`python -m src.pipeline`) | Empty Bronze logs a warning and writes nothing |
| QC | `src/processing/qc.py` | Range, dual-gauge cross-check, spike, flatline, missing checks; flags are never silently dropped | Flagged values remain visible downstream |
| Features | `src/processing/features.py` | Rolling pressure/rain/humidity/wind features, cyclical hour encodings, Open-Meteo join, 30-day rolling bias correction with insufficiency flags | Missing joins degrade gracefully; surrogate labelling is preserved |
| Models | `src/models/{rain_risk,anomaly,radiation_cal,et0,heat}.py` | M1–M5 inference (see [`ml-pipeline.md`](ml-pipeline.md)) | M1 serves `demo mode: persistence baseline` unless real `data/gold/features.parquet` exists; M3 falls back to Open-Meteo shortwave when the radiation channel is flagged |
| Decision engine | `src/decision/rules.py` | Maps model outputs to `Advisory` objects (`rain_risk`, `irrigation`, `heat_stress`) with severity tiers, EAT validity windows, and evidence payloads | No silent suppression: advisories carry the thresholds that fired them |
| Serving store | `src/api/store.py` | Loads Silver/Gold Parquet, recomputes ET₀/rain-risk/heat/advisories, exposes latest/history/range/forecast | Missing Parquet ⇒ labelled `demo_climatology` Silver and derived Gold are built deterministically (`src/demo_data.py`) |
| API | `src/api/main.py`, `schemas.py` | FastAPI endpoints, strict CORS from `FRONTEND_ORIGIN`, per-IP rate limiting, `/simulate` scenario engine | See [`api-reference.md`](api-reference.md) |
| Assistant | `src/llm/explainer.py` | Tools-first grounding, numeric verification, refusal handling, bilingual deterministic fallback | Groq → Gemini → deterministic agro-engine |
| Alerts | `src/alerts/telegram.py` | Telegram delivery of `warning`-severity advisories with cooldown and offline queue | Without `TELEGRAM_BOT_TOKEN`, delivery is skipped and logged |
| Frontend | `web/src/**` | React 18 + Vite dashboard: live station, catchment map, irrigation planner, alerts feed, USSD/SMS simulator, Ask Sentinel, architecture page | `?demo=1` + cached `localStorage` snapshots with OFFLINE/DEMO badges |

## 3. Data storage and the optional Supabase mirror

The serving source of truth is **local Parquet** under `data/bronze|silver|gold`. `src/ingest/scheduler.py` performs a best-effort Supabase upsert when `SUPABASE_URL`/`SUPABASE_KEY` are set; the platform runs fully without them (ADR-001 addendum in [`decisions.md`](decisions.md)).

## 4. Security posture

- Secrets are read server-side from environment variables only; the frontend has no key input, and legacy client-side keys are actively removed from `localStorage` on the Ask Sentinel page.
- CORS origins come exclusively from `FRONTEND_ORIGIN` (wildcards are stripped); a custom middleware rejects disallowed origins with 403.
- Per-IP sliding-window rate limiting returns 429 with `Retry-After`.
- Simulation payloads come only from `config/scenarios.json`; responses are labelled `simulated: true`.
- Pre-commit `detect-secrets` hook and `.gitignore` protect against committing credentials.

## 5. Deployment topology

- **Local:** `scripts/start_demo.sh|ps1` or `docker compose up --build` (API 8000, dashboard 5173).
- **Hosted (free tier):** Render Docker web service (`render.yaml`, health check `/health`) for the API; Vercel/Netlify static build of `web/` for the dashboard. CI can trigger both via repository secrets. See [`deployment.md`](deployment.md).

## 6. Known architectural boundaries

1. Single-station scope: all advisories reference the JKUAT Conduit station; per-field spatial interpolation is future work, and the map page labels its sector markers as illustrative.
2. Live station history is not vendored; ML serving therefore defaults to the labelled persistence baseline unless a real Gold Parquet is present.
3. USSD/SMS are in-browser simulators; Telegram is the only live push channel.
