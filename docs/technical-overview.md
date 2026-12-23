# Technical Overview — Conduit Sentinel

Conduit Sentinel is a FastAPI + React/Vite agro-meteorological decision-support platform built around the JKUAT Conduit station in Juja, Kenya. It converts station telemetry into irrigation, rain-risk, spray-window, and heat-stress advisories, with a grounded bilingual (English/Kiswahili) assistant and an interactive simulation studio.

## Stack (as pinned in `requirements.txt` and `web/package.json`)

| Area | Technologies |
| :--- | :--- |
| Backend | Python ≥ 3.11, FastAPI 0.111.0, Uvicorn 0.30.1, Pydantic 2.7.1, slowapi 0.1.9 (declared), httpx 0.27.0, requests 2.32.3, python-dotenv 1.0.1 |
| Data / ML | pandas 2.2.2, PyArrow 15.0.2, NumPy 1.26.4, scikit-learn 1.5.0, LightGBM 4.3.0, statsmodels 0.14.2, pvlib 0.11.0 |
| LLM clients | Groq (`api.groq.com/openai/v1`), Google Gemini (`generativelanguage.googleapis.com/v1beta`) — both called with `urllib` from the backend; optional |
| Messaging | Telegram Bot API via `requests` (`python-telegram-bot` is declared for future use) |
| Scraping (fallback mode) | BeautifulSoup 4.12.3 (used only by the documented PAGE_SCRAPE collector path) |
| Frontend | React 18.3.1, Vite 5.2.13, TypeScript 5.4.5, Tailwind CSS 3.4.4, Recharts 2.12.7, Leaflet 1.9.4 / react-leaflet 4.2.1, three 0.160 + @react-three/fiber 8 + drei 9, framer-motion 11, react-router-dom 6 |
| Testing / quality | pytest 8.2.2, pytest-asyncio 0.23.7, Hypothesis 6.104.2, ruff 0.4.10, black 24.4.2, pre-commit 3.7.1, detect-secrets 1.5.0 |

## Repository layout

```
config/scenarios.json        Documented /simulate presets (labelled simulated)
data/bronze|silver|gold       Medallion Parquet layers (bronze carries the ERA5 archive metadata)
models/m1..m5/*/model_card.md Per-model documentation
scripts/                      Demo launchers + offline evaluation reproducers
src/api                       FastAPI app, schemas, serving store
src/ingest                    Collectors, retry helpers, scheduler
src/processing                QC and feature engineering
src/models                    M1–M5 implementations
src/decision                 Threshold engine producing advisories
src/llm                       Ask Sentinel explainer (grounding, refusal, fallbacks)
src/alerts                    Telegram dispatcher
src/demo_data.py              Labelled demo climatology generator
tests/                        pytest suite (see testing.md)
web/                          React dashboard
docs/                         This documentation set
```

## Key runtime flows

1. **Serving startup** (`src/api/main.py`): `.env` is loaded; `AppStore` loads Silver/Gold Parquet (or labelled demo data), fits M2 on available temperature history, trains M1 only when a real Gold file exists, then recomputes ET₀, rain risk, heat classification, and advisories.
2. **Dashboard polling** (`web/src/context/AppContext.tsx`): six parallel GETs (`/observations/latest`, `/advisories`, `/forecast`, `/risk/rain`, `/irrigation`, `/health`) every 60 s; successful snapshots are cached to `localStorage`; total failure raises an OFFLINE banner and serves the cached snapshot.
3. **Ask Sentinel** (`POST /assistant`): tools are always invoked first; refusal screening runs before any cloud call; Groq is tried before Gemini; every cloud answer passes `verify_numeric_grounding()`; any failure path lands on the deterministic bilingual agro-engine.
4. **Simulation studio** (`POST /simulate`): documented presets from `config/scenarios.json` are overlaid with user slider values, run through the same QC/physics/decision code paths, and returned labelled `simulated: true`; the frontend applies the result globally until reset.

## Honesty labels (cross-cutting)

Every layer tags the provenance of the data it serves: `conduit` (live station), `historical_surrogate` (ERA5 evaluation archive), `demo_climatology` (zero-key startup data), and `simulated: true` (studio scenarios). The UI surfaces these labels in badges and chart captions.

## Scope boundaries acknowledged in-code

- Advisory outputs are decision support, not guarantees; spray guidance always defers to the product label and PPE.
- The rain-risk model's offline evaluation was performed on ERA5 surrogate data (`docs/validation_report.md`), and 24 h persistence currently beats the GBDT on PR-AUC; those numbers are reported verbatim, including where the baseline wins.
- USSD/SMS are browser simulators; Africa's Talking/Safaricom integration is roadmap.
