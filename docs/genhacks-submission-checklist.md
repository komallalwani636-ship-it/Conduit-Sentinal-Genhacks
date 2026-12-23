# GenHacks 2026 — Conduit Sentinel Submission Checklist

**Track:** Healthcare & Environmental  
**Repository:** `https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks` (public)  
**Judging criteria:** Impact 25% · Technical execution 25% · Creativity 25% · Presentation 25%

---

## 1. Submission requirements

| Requirement | Status |
|---|---|
| Public GitHub repository | ✅ `https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks` |
| Project description (Devpost) | ✅ Section 2 below — ready to paste |
| Demo video (≤ 3 minutes) | ⬜ Record using the outline in Section 5 |
| Track selected | ✅ Healthcare & Environmental |
| Team members added on Devpost | ⬜ Add every contributor on the Devpost team page before submitting |
| Deployed live demo | ✅ Dashboard: `https://conduit-sentinel-genhacks.vercel.app` |

---

## 2. Project description (paste into Devpost)

**Conduit Sentinel — Intelligent Agricultural Water & Environmental Monitoring**

Conduit Sentinel turns the telemetry of the JKUAT Conduit weather station in Juja, Kenya into localised agricultural water and environmental decisions. It ingests station readings alongside open climate data (Open-Meteo forecast/ERA5, NASA POWER), runs a Medallion pipeline (Bronze → Silver → Gold Parquet) with six-tier quality control — including dual tipping-bucket rain-gauge cross-checks — and computes FAO-56 Penman-Monteith reference evapotranspiration, a crop-coefficient water balance with a 7-day irrigation schedule, WBGT occupational heat-stress classification, rolling anomaly detection, and rain-risk probabilities.

A deterministic decision engine converts these outputs into structured advisories (rain-risk warning/watch/info, irrigation dosage, heat-stress guidance) that carry evidence payloads and East-Africa-Time validity windows. Delivery surfaces are a responsive React dashboard (live station view with 3D visualisation, catchment map, irrigation planner, alerts feed), an interactive Simulation Studio for stress-testing storms, heatwaves, droughts, and sensor faults, a grounded bilingual (English/Kiswahili) Ask Sentinel assistant, optional Telegram alert dispatch, and an in-browser USSD/SMS simulator that demonstrates the planned feature-phone last mile.

**How it was built.** Python 3.11 backend: FastAPI, pandas/PyArrow, scikit-learn/LightGBM/statsmodels/pvlib for the model layer, and a tools-first LLM explainer that calls backend endpoints before generating anything, verifies every numeric claim against tool outputs, refuses out-of-scope prompts, and degrades to a deterministic bilingual rule engine when no cloud key is configured (Groq first, Gemini second, offline engine last). React 18 + Vite + TypeScript + Tailwind CSS frontend with Recharts visualisations, Leaflet mapping, and three.js station visuals. Quality gates: 123 passing pytest tests (property-based tests included), ruff/black in CI, pre-commit secret scanning.

**Tools used.** FastAPI, Uvicorn, pandas, PyArrow, scikit-learn, LightGBM, statsmodels, pvlib, pytest, Hypothesis, ruff, black, pre-commit, detect-secrets; React, Vite, TypeScript, Tailwind CSS, Recharts, Leaflet, three.js/@react-three/fiber, framer-motion; Open-Meteo, NASA POWER, Conduit portal (JHUB Africa), Groq, Google Gemini (optional), Telegram Bot API, Supabase (optional mirror), Render + Vercel (free-tier hosting).

**Honest scope note:** No farmer adoption, yield, or water-saving figures are claimed. Impact is framed with explicit assumptions in `docs/impact.md`. M1 offline evaluation is on ERA5 surrogate data; the 24-hour persistence baseline currently outperforms the GBDT on that surrogate and both numbers are reported verbatim.

---

## 3. Problem statement

Regional weather forecasts cover tens of kilometres. Farm decisions are hectare-scale. Around Juja and Kiambu County, mis-timed irrigation wastes pumped water ahead of localised rain, sprays wash off or drift in gusty convective weather, field workers lack WBGT-based heat guidance, and many smallholders use 2G feature phones and prefer Kiswahili. Conduit Sentinel exists to close that granularity and access gap using one well-instrumented station, open climate data, and physics-first advisory logic.

---

## 4. Solution and impact

See `docs/impact.md` for the full impact framing with explicit assumptions.

Key decisions enabled:

1. **Skip unnecessary irrigation before rain** — FAO-56 ET₀ water balance flags when root-zone deficit stays above the −20 mm threshold or upcoming rainfall offsets demand.
2. **Avoid washed-off or drifting pesticide sprays** — Conservative spray-window warnings hold application when wind exceeds 4.0 m/s or 3-hour rain risk exceeds 0.25.
3. **Protect worker safety during peak heat** — WBGT heat-stress advisories trigger shade/hydration guidance during 10:00–15:00 EAT.

Scaling conditions before claiming real-world impact at scale:

1. Live local validation on multi-season Conduit@Empathy station telemetry.
2. Spatial coverage beyond the single JKUAT station point.
3. Accessible telecom delivery via Africa's Talking pilot.
4. Controlled field measurement season comparing farmers with and without Sentinel advisories.

---

## 5. Demo video outline (≤ 3 minutes)

Record against a running local or hosted demo. Dashboard: `https://conduit-sentinel-genhacks.vercel.app`

1. **0:00–0:20 — Hook.** Live Station page; state the problem while the 3D station rig and QC-verified channel table are visible.
2. **0:20–0:50 — Data trust.** Show the source badge (`demo_climatology`), explain Bronze → Silver → Gold in one sentence, highlight the dual rain-gauge cross-check (`CROSS_FAIL`) and QC labels.
3. **0:50–1:20 — Water decisions.** Open Irrigation Planner; show ET₀, Kc, soil-water balance, 7-day schedule with a rain-rest day.
4. **1:20–1:50 — Risk and safety.** Show `/risk/rain` on the Live Station card (mention `demo mode: persistence baseline`), then the Alerts feed and a WBGT heat-stress advisory.
5. **1:50–2:20 — Simulation Studio.** Run the `sensor_fault` preset; show `CROSS_FAIL` flags and an advisory firing, then `storm`. Responses labelled `simulated: true`.
6. **2:20–2:40 — Ask Sentinel.** Ask "Should I irrigate my maize today?" then "Je, ninaweza kumwagilia mazao leo?"; expand the evidence panel; ask an out-of-scope question to show refusal.
7. **2:40–3:00 — Close.** USSD/SMS simulator on the Farmer Dispatch page; then the honesty slide: surrogate-only ML validation, single-station scope, no field-trial claims, repository link.

Recording notes: capture at 1600×900 or larger; export ≤ 3:00.

---

## 6. Technology stack summary

| Category | Technologies |
|---|---|
| Backend | Python 3.11, FastAPI, Uvicorn, Pydantic 2 |
| Data & ML | pandas, PyArrow, scikit-learn, LightGBM, statsmodels, pvlib |
| Frontend | React 18, Vite 5, TypeScript 5, Tailwind CSS 3, Recharts, Leaflet, three.js |
| AI assistant | Groq (primary), Google Gemini (fallback), deterministic offline engine (terminal fallback) |
| Hosting | Render (backend, free tier) + Vercel (frontend, free tier) |
| Testing | pytest (123 passing), Hypothesis, ruff, black, detect-secrets |

---

## 7. Architecture summary

Five-layer Medallion pipeline (Bronze → Silver → Gold Parquet) feeding five physics-first models, a threshold-based decision engine, a FastAPI server, and a React dashboard. Full diagram at `docs/architecture.svg` and `docs/architecture.md`.

Deployed endpoints:
- **Backend API:** `https://conduit-sentinel-api-whny.onrender.com`
- **Frontend dashboard:** `https://conduit-sentinel-genhacks.vercel.app`

---

## 8. GitHub repository requirements

- [x] Repository is public
- [x] `README.md` present with setup instructions
- [x] `LICENSE` present (MIT)
- [x] No secrets committed (`.env` in `.gitignore`, `detect-secrets` pre-commit hook)
- [x] Tests present and passing (`pytest -q` → 123 passed)
- [x] CI workflow present (`.github/workflows/ci.yml`)

---

## 9. Testing and verification

```bash
pip install -r requirements.txt
pytest -q
# Expected: 123 passed
```

Pre-submission quality gates:

- [x] `pytest -q` → 123 passed (verified)
- [x] Frontend production build passes (`cd web && npm ci && npm run build`)
- [x] Backend starts in zero-key demo mode and all core endpoints return 200
- [x] No secrets committed
- [x] `render.yaml` valid, `FRONTEND_ORIGIN` set to `https://conduit-sentinel-genhacks.vercel.app`
- [x] `VITE_API_URL` set to `https://conduit-sentinel-api-whny.onrender.com` in Vercel project settings
- [ ] Demo video recorded (≤ 3 minutes)
- [ ] All team members added on Devpost

---

## 10. Git commands to publish

From the repository root:

```bash
git add -A
git commit -m "GenHacks 2026 final submission"
git push origin main
```

After pushing, verify that Render and Vercel pick up the latest commit automatically via their GitHub integrations.
