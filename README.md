# Conduit Sentinel

**Physics-first agricultural water and environmental monitoring for smallholder farmers in Juja, Kenya.**

[![Tests](https://img.shields.io/badge/tests-123%20passed-brightgreen)](docs/testing.md)
[![Backend](https://img.shields.io/badge/API-Render-blue)](https://conduit-sentinel-api-whny.onrender.com/health)
[![Frontend](https://img.shields.io/badge/Dashboard-Vercel-black)](https://conduit-sentinel-genhacks.vercel.app)

---

## Problem

Regional weather forecasts cover tens of kilometres. Farm decisions are hectare-scale. Around Juja and Kiambu County, mis-timed irrigation wastes pumped water ahead of localised rain, pesticide sprays wash off or drift in gusty convective weather, field workers lack heat-stress guidance, and many smallholders use 2G feature phones and prefer Kiswahili. No existing tool bridges that granularity and access gap from a single well-instrumented station.

---

## Solution

Conduit Sentinel ingests telemetry from the JKUAT Conduit weather station (`-1.0982°, 37.0144°`) alongside open climate data (Open-Meteo forecast/ERA5, NASA POWER), runs it through a Medallion data pipeline with six-tier quality control, and converts the result into structured irrigation, rain-risk, spray-window, and heat-stress advisories. A grounded bilingual (English/Kiswahili) assistant answers farmer questions from real sensor values. An interactive Simulation Studio lets users stress-test storm, heatwave, drought, and sensor-fault scenarios against the same physics and decision code.

The platform runs fully with zero API keys — demo climatology covers the complete experience.

---

## Live demo

| Service | URL |
|---|---|
| Dashboard | [https://conduit-sentinel-genhacks.vercel.app](https://conduit-sentinel-genhacks.vercel.app) |
| API | [https://conduit-sentinel-api-whny.onrender.com](https://conduit-sentinel-api-whny.onrender.com) |
| API docs (Swagger) | [https://conduit-sentinel-api-whny.onrender.com/docs](https://conduit-sentinel-api-whny.onrender.com/docs) |

> The backend runs on Render's free tier and sleeps after 15 minutes of inactivity. The first request after idle may take ~30 seconds. The dashboard shows an OFFLINE banner and falls back to cached demo data while the backend wakes up.

---

## Screenshots

| Live Station | Simulation Studio | Irrigation Planner |
|---|---|---|
| ![Live Station](docs/screenshots/01-live-station-top.png) | ![Simulation Studio](docs/screenshots/04-simulation-studio-severe-storm.png) | ![Irrigation Planner](docs/screenshots/06-irrigation-planner-7day-chart.png) |

| Catchment Map | Ask Sentinel (Kiswahili) | Alerts Feed |
|---|---|---|
| ![Catchment Map](docs/screenshots/07-catchment-map-tiles-markers.png) | ![Ask Sentinel](docs/screenshots/08-ask-sentinel-kiswahili-evidence.png) | ![Alerts Feed](docs/screenshots/10-alerts-feed.png) |

---

## Key features

- **Medallion data pipeline** — Bronze (raw, append-only) → Silver (QC-flagged) → Gold (model-ready features) as local Parquet; optional Supabase mirror.
- **Six-tier quality control** — range bounds, dual rain-gauge cross-check (Δ ≤ 2 mm), spike detection (5σ), flatline detection, missing values, and paired-sensor cross-checks. Flagged values remain visible downstream; nothing is silently dropped.
- **Five models** — M1 rain-risk (monotone-constrained LightGBM), M2 anomaly (z-score + Isolation Forest), M3 radiation calibration (SI1145 indices → W/m²), M4 FAO-56 Penman-Monteith ET₀ with 7-day irrigation schedule, M5 WBGT heat-stress classification.
- **Decision engine** — threshold-based `rain_risk`, `irrigation`, and `heat_stress` advisories with evidence payloads and East Africa Time validity windows.
- **Ask Sentinel** — tools-first grounded bilingual assistant (English/Kiswahili). Calls backend endpoints before generating any answer. Falls back to a deterministic offline rule engine when no cloud keys are configured. Groq is tried first, then Gemini, then the offline engine.
- **Simulation Studio** — five documented presets (normal, storm, heatwave, drought, sensor_fault) run through the same QC, physics, and decision code. All simulation responses are labelled `simulated: true`.
- **Honest data labelling** — every API response tags provenance: `conduit`, `historical_surrogate`, `demo_climatology`, or `simulated: true`.

---

## How it works

```
Conduit portal (JHUB Africa)   Open-Meteo (forecast + ERA5)   NASA POWER (daily climatology)
        │                               │                               │
        └───────────────┬───────────────┴───────────────────────────────┘
                        ▼
              src/ingest/*  (collectors, retry, dedup)
                        ▼
              data/bronze/*.parquet        ← raw, append-only
                        ▼
              src/processing/qc.py         ← six-tier QC flagging
                        ▼
              data/silver/*.parquet        ← QC-flagged observations
                        ▼
              src/processing/features.py   ← rolling features, bias correction
                        ▼
              data/gold/features.parquet   ← model-ready features
                        ▼
     ┌──────────────────────────────────────────────────────────────┐
     │  src/models/*  M1 rain-risk · M2 anomaly · M3 radiation     │
     │                M4 ET₀/irrigation · M5 heat stress           │
     └──────────────────────────────────────────────────────────────┘
                        ▼
              src/decision/rules.py        ← advisory engine
                        ▼
              src/api/main.py (FastAPI) ←── src/llm/explainer.py (Ask Sentinel)
                        ▼
              web/ (React + Vite dashboard)
```

---

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.11, FastAPI 0.111, Uvicorn, Pydantic 2 |
| Data | pandas 2.2, PyArrow, NumPy |
| ML | scikit-learn 1.5, LightGBM 4.3, statsmodels 0.14, pvlib 0.11 |
| API security | Strict-allowlist CORS, per-IP sliding-window rate limiting, server-side-only secrets |
| Frontend | React 18, Vite 5, TypeScript 5, Tailwind CSS 3, Recharts, Leaflet, three.js, framer-motion |
| Testing | pytest 8.2 (123 passing), Hypothesis, ruff, black, detect-secrets |
| Hosting | Render (Docker, free tier) + Vercel (static, free tier) |

---

## Data sources

| Source | Usage | Key required |
|---|---|---|
| JKUAT Conduit portal (JHUB Africa) | Live station telemetry — 15 sensor channels | Yes (`CONDUIT_EMAIL` / `CONDUIT_PASSWORD`) |
| Open-Meteo | Hourly forecast + ERA5 reanalysis (non-commercial use) | No |
| NASA POWER | Daily historical climatology for radiation calibration | No |
| Built-in demo climatology (`src/demo_data.py`) | Zero-key offline mode | No |

---

## Local setup

```bash
# Clone
git clone https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks.git
cd Conduit-Sentinal-Genhacks

# Backend
python -m venv .venv
# Windows:    .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # Windows: copy .env.example .env

# Frontend
cp web/.env.example web/.env
```

One-command start (zero keys required):

```bash
# macOS/Linux
bash scripts/start_demo.sh

# Windows PowerShell
.\scripts\start_demo.ps1

# Docker Compose
docker compose up --build
```

Manual start:

```bash
# Terminal 1 — backend
python -m uvicorn src.api.main:app --host 127.0.0.1 --port 8000

# Terminal 2 — frontend
cd web && npm install && npm run dev
```

Dashboard: `http://localhost:5173/?demo=1`  
API docs: `http://127.0.0.1:8000/docs`

---

## Environment variables

### Backend (`.env`)

| Variable | Purpose | Required |
|---|---|---|
| `CONDUIT_EMAIL` / `CONDUIT_PASSWORD` | Live Conduit portal ingestion | Only for live station data |
| `CONDUIT_DEMO` | Set `1` for labelled demo climatology ingestion | No |
| `GROQ_API_KEY` | Cloud LLM for Ask Sentinel (server-side only) | No |
| `GEMINI_API_KEY` | Fallback cloud LLM (server-side only) | No |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Telegram advisory delivery | No |
| `SUPABASE_URL` / `SUPABASE_KEY` | Optional database mirror | No |
| `FRONTEND_ORIGIN` | CORS allowlist — comma-separated origins | Yes for hosted deploys |

### Frontend (`web/.env`)

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend base URL consumed by the Vite build |

---

## API overview

Base URL (hosted): `https://conduit-sentinel-api-whny.onrender.com`  
Interactive docs: `/docs`

| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Service status and data freshness |
| `/observations/latest` | GET | Latest QC-flagged sensor readings + 24h history |
| `/observations?from=&to=` | GET | Historical observations (max 7-day window) |
| `/forecast` | GET | Hourly + daily forecast from Open-Meteo |
| `/risk/rain` | GET | Rain-risk probabilities (3h and 24h horizons) |
| `/irrigation` | GET | FAO-56 ET₀, water balance, 7-day irrigation schedule |
| `/advisories` | GET | Active advisories (rain_risk, irrigation, heat_stress) |
| `/assistant` | POST | Ask Sentinel — grounded bilingual question answering |
| `/simulate/scenarios` | GET | Available simulation presets |
| `/simulate` | POST | Run a what-if scenario through the full pipeline |

See [`docs/api-reference.md`](docs/api-reference.md) for full request/response schemas.

---

## Testing

```bash
pip install -r requirements.txt
pytest -q
```

**123 passed.** The suite covers API behaviour, QC completeness and idempotence, feature-engineering leakage invariants, model property tests (monotonicity, boundary values, probability ranges), decision-engine threshold boundaries, assistant grounding and refusal, security (CORS, rate limiting), and Telegram dispatch.

See [`docs/testing.md`](docs/testing.md) for the full inventory.

---

## Deployment

| Component | Platform | Config |
|---|---|---|
| Backend API | Render (Docker, free tier) | `render.yaml`, `Dockerfile` |
| Frontend dashboard | Vercel (static, free tier) | Root directory `web`, build `npm run build`, output `dist` |

Set `VITE_API_URL=https://conduit-sentinel-api-whny.onrender.com` in Vercel project settings.  
Set `FRONTEND_ORIGIN=https://conduit-sentinel-genhacks.vercel.app` in Render environment settings.

See [`docs/deployment.md`](docs/deployment.md) for the full deployment guide.

---

## Dashboard pages

| Route | Page |
|---|---|
| `/` | Live Station — real-time sensor readings, QC flags, anomaly scores, 24h trends, 3D station rig |
| `/irrigation` | Irrigation Planner — FAO-56 ET₀, water balance, 7-day schedule |
| `/map` | Catchment Map — Leaflet map with station marker and advisory overlays |
| `/alerts` | Alerts Feed — active and historical advisories |
| `/ask` | Ask Sentinel — bilingual grounded assistant |
| `/dispatch` | Farmer Dispatch — USSD/SMS simulator |
| `/how-it-works` | How It Works — architecture and data-flow explanation |

---

## Limitations and honest notes

- **No live farmer deployment.** No yield, water-saving, or adoption figures are claimed. See [`docs/impact.md`](docs/impact.md).
- **M1 offline evaluation is on ERA5 surrogate data**, not live Conduit gauge data. The 24-hour persistence baseline currently outperforms the GBDT on PR-AUC on this surrogate. Both numbers are reported verbatim in [`docs/validation_report.md`](docs/validation_report.md).
- **USSD/SMS delivery is a browser simulator.** Africa's Talking integration is roadmap.
- **Single-station scope.** All advisories reference the JKUAT Conduit station; per-field spatial interpolation is future work.
- **AI pair-programming assistants** were used during development and are disclosed here.

---

## Documentation

| File | Description |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | System architecture and component inventory |
| [`docs/data-pipeline.md`](docs/data-pipeline.md) | Medallion pipeline (Bronze → Silver → Gold) |
| [`docs/data-dictionary.md`](docs/data-dictionary.md) | Sensor catalogue and QC thresholds |
| [`docs/ml-pipeline.md`](docs/ml-pipeline.md) | M1–M5 model design and serving paths |
| [`docs/validation_report.md`](docs/validation_report.md) | M1 walk-forward validation metrics |
| [`docs/responsible_ai.md`](docs/responsible_ai.md) | 36-prompt bilingual responsible-AI evaluation |
| [`docs/api-reference.md`](docs/api-reference.md) | FastAPI endpoint reference |
| [`docs/deployment.md`](docs/deployment.md) | Deployment guide |
| [`docs/decisions.md`](docs/decisions.md) | Architecture Decision Records and free-tier cost register |
| [`docs/impact.md`](docs/impact.md) | Impact framing with explicit assumptions |
| [`docs/testing.md`](docs/testing.md) | Test inventory and verification checklist |

---

## License

MIT — see `LICENSE`. Open-Meteo and OpenStreetMap tile data are used under non-commercial terms; see [`docs/decisions.md`](docs/decisions.md) ADR-002 and ADR-011.
