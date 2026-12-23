# Conduit Sentinel

**Intelligent Agricultural Water & Environmental Monitoring**

Conduit Sentinel turns the telemetry of the JKUAT Conduit weather station in Juja, Kiambu County, Kenya into localised agricultural water and environmental decisions. It ingests station readings alongside open climate data (Open-Meteo forecast/ERA5, NASA POWER), runs a Medallion pipeline (Bronze → Silver → Gold Parquet) with six-tier quality control — including dual tipping-bucket rain-gauge cross-checks — and computes FAO-56 Penman-Monteith reference evapotranspiration, a crop-coefficient water balance, WBGT occupational heat-stress classification, rolling anomaly detection, and rain-risk probabilities.

> **Submission:** GenHacks 2026, Healthcare & Environmental track.
> **Repository:** `https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks`
>
> **Project history:** This project was originally developed during an earlier academic hackathon context and is submitted to GenHacks 2026 after an audit-and-polish pass (documentation, verification, honesty labelling). That history is preserved in `docs/decisions.md` for licensing provenance.

---

## Screenshots

| Live Station | Simulation Studio | Irrigation Planner |
|---|---|---|
| ![Live Station](docs/screenshots/01-live-station-top.png) | ![Simulation Studio](docs/screenshots/04-simulation-studio-severe-storm.png) | ![Irrigation Planner](docs/screenshots/06-irrigation-planner-7day-chart.png) |

| Catchment Map | Ask Sentinel (Kiswahili) | Alerts Feed |
|---|---|---|
| ![Catchment Map](docs/screenshots/07-catchment-map-tiles-markers.png) | ![Ask Sentinel](docs/screenshots/08-ask-sentinel-kiswahili-evidence.png) | ![Alerts Feed](docs/screenshots/10-alerts-feed.png) |

---

## Quick start (zero API keys required)

```bash
# 1. Clone
git clone https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks.git
cd Conduit-Sentinal-Genhacks

# 2. Backend
python -m venv .venv
# Windows:   .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env     # or: cp .env.example .env

python -m uvicorn src.api.main:app --host 127.0.0.1 --port 8000

# 3. Frontend (separate terminal)
cd web
npm install
npm run dev
```

Dashboard: `http://localhost:5173/?demo=1` · API docs: `http://127.0.0.1:8000/docs`

One-command alternatives: `bash scripts/start_demo.sh` (macOS/Linux) or `.\scripts\start_demo.ps1` (Windows).

---

## Features

- **Medallion data pipeline** — Bronze (raw, append-only) → Silver (QC-flagged) → Gold (model-ready features), all as local Parquet; optional Supabase mirror.
- **Six-tier quality control** — range, dual rain-gauge cross-check, spike, flatline, missing, and paired-sensor checks. Flagged values remain visible downstream.
- **Five physics-first models** — M1 rain-risk (LightGBM, monotone-constrained), M2 anomaly (z-score + Isolation Forest), M3 radiation calibration (SI1145 → W/m²), M4 FAO-56 ET₀ + 7-day irrigation schedule, M5 WBGT heat-stress classification.
- **Decision engine** — threshold-based `rain_risk`, `irrigation`, and `heat_stress` advisories carrying evidence payloads and EAT validity windows.
- **Ask Sentinel** — tools-first grounded bilingual (English/Kiswahili) assistant; deterministic offline fallback when no cloud keys are configured (Groq first, Gemini second, offline engine last).
- **Simulation Studio** — interactive what-if scenarios (storm, heatwave, drought, sensor fault) through the same QC/physics/decision code paths, labelled `simulated: true`.
- **Honest data labelling** — every layer tags provenance: `conduit`, `historical_surrogate`, `demo_climatology`, or `simulated: true`.

---

## Stack

| Layer | Technologies |
|---|---|
| Backend | Python ≥ 3.11, FastAPI, Uvicorn, Pydantic, pandas, PyArrow |
| ML | scikit-learn, LightGBM, statsmodels, pvlib |
| API security | CORS strict-allowlist, per-IP rate limiting, server-side-only secrets |
| Frontend | React 18 + Vite + TypeScript + Tailwind CSS, Recharts, Leaflet, three.js |
| Testing | pytest (123 passing), Hypothesis, ruff, black, detect-secrets |

---

## Running the tests

```bash
pip install -r requirements.txt
pytest -q
```

Expected: **123 passed**. See `docs/testing.md` for the full test inventory.

---

## Deployment

Backend (Render Docker) and frontend (Vercel) — both free tier. See `docs/deployment.md` for step-by-step instructions.

Hosted API base URL: `https://conduit-sentinel-api-whny.onrender.com`

---

## Documentation

| Document | Description |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | System architecture and component inventory |
| [`docs/data-pipeline.md`](docs/data-pipeline.md) | Medallion pipeline (Bronze → Silver → Gold) |
| [`docs/data-dictionary.md`](docs/data-dictionary.md) | Sensor catalogue and QC thresholds |
| [`docs/ml-pipeline.md`](docs/ml-pipeline.md) | M1–M5 model design and serving paths |
| [`docs/validation_report.md`](docs/validation_report.md) | M1 walk-forward metrics (verbatim, including where the baseline wins) |
| [`docs/responsible_ai.md`](docs/responsible_ai.md) | 36-prompt bilingual responsible-AI evaluation |
| [`docs/api-reference.md`](docs/api-reference.md) | FastAPI endpoint reference |
| [`docs/deployment.md`](docs/deployment.md) | Local, Docker, Render, Vercel deployment |
| [`docs/decisions.md`](docs/decisions.md) | Architecture Decision Records and free-tier cost register |
| [`docs/impact.md`](docs/impact.md) | Impact framing with explicit assumptions (no unverified claims) |
| [`docs/genhacks-submission-checklist.md`](docs/genhacks-submission-checklist.md) | GenHacks 2026 submission pack |

---

## Honesty and scope

- No live farmer deployment, yield figures, or water-saving numbers are claimed. See `docs/impact.md`.
- M1 offline evaluation is on ERA5 `historical_surrogate` data, not live Conduit gauge data. The 24-hour persistence baseline currently outperforms the GBDT on PR-AUC on this surrogate; both numbers are reported verbatim in `docs/validation_report.md`.
- USSD/SMS delivery is a browser simulator; Africa's Talking integration is roadmap.
- AI pair-programming assistants were used during development and are disclosed here.

---

## Licence

This repository is submitted to GenHacks 2026 as an academic, non-commercial hackathon project. See `docs/decisions.md` for the non-commercial use acknowledgements covering Open-Meteo and OpenStreetMap tile data.
