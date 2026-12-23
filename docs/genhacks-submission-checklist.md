# GenHacks 2026 Submission Pack — Conduit Sentinel

Track (recommended): **Healthcare & Environmental**.
Repository: `https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks` (public).
Judging criteria alignment: Impact 25% · Technical execution 25% · Creativity 25% · Presentation 25%.

## 1. Submission requirements checklist

| Requirement | Status in this repository |
| :--- | :--- |
| Project description (what it does, how it was built, tools used) | Section 2 below — ready to paste into Devpost |
| Demo video (≤ 3 minutes) | Outline in Section 6 — record against a running local demo (`scripts/start_demo.*`) |
| Public GitHub repository | Push this repository to `komallalwani636-ship-it/Conduit-Sentinal-Genhacks`; exact git commands in Section 7 |
| Selected competition track | Healthcare & Environmental (worker heat-stress safety + agricultural water/environment monitoring) |
| Team members added to Devpost | **Team action item** — add every contributor on the Devpost team page before submitting |

## 2. Project description (Devpost-ready)

**Conduit Sentinel — Intelligent Agricultural Water & Environmental Monitoring.**

Conduit Sentinel turns the telemetry of the JKUAT Conduit weather station in Juja, Kenya, into localized agricultural water and environmental decisions. It ingests station readings alongside open climate data (Open-Meteo forecast/ERA5, NASA POWER), runs a Medallion pipeline (Bronze → Silver → Gold Parquet) with six-tier quality control — including dual tipping-bucket rain-gauge cross-checks — and computes FAO-56 Penman-Monteith reference evapotranspiration, a crop-coefficient water balance with a 7-day irrigation schedule, WBGT occupational heat-stress classification, rolling anomaly detection, and rain-risk probabilities. A deterministic decision engine converts these outputs into structured advisories (rain-risk warning/watch/info, irrigation dosage, heat-stress guidance) that carry their evidence payloads and East-Africa-Time validity windows. Delivery surfaces are a responsive React dashboard (live station view with 3D visualisation, catchment map, irrigation planner, alerts feed), an interactive Simulation Studio for stress-testing storms, heatwaves, droughts, and sensor faults, a grounded bilingual (English/Kiswahili) Ask Sentinel assistant, optional Telegram alert dispatch, and an in-browser USSD/SMS simulator that demonstrates the planned feature-phone last mile.

**How it was built.** Python ≥ 3.11 backend: FastAPI serving a local-Parquet store (optional Supabase mirror), pandas/PyArrow data processing, scikit-learn/LightGBM/statsmodels/pvlib for the model layer, and a tools-first LLM explainer that calls backend endpoints before generating anything, verifies every numeric claim against tool outputs, refuses out-of-scope prompts, and degrades to a deterministic bilingual rule engine when no cloud key is configured (Groq first, Gemini second, offline engine last). React 18 + Vite + TypeScript + Tailwind frontend with Recharts visualisations, Leaflet mapping, and three.js station visuals. Quality gates: 123 passing pytest tests (property-based tests included), ruff/black in CI, pre-commit secret scanning, and reproducible offline evaluation scripts for the rain-risk model and the assistant's responsible-AI suite.

**Tools used.** FastAPI, Uvicorn, pandas, PyArrow, scikit-learn, LightGBM, statsmodels, pvlib, pytest, Hypothesis, ruff, black, pre-commit, detect-secrets; React, Vite, TypeScript, Tailwind CSS, Recharts, Leaflet, three.js/@react-three/fiber, framer-motion; Open-Meteo, NASA POWER, Conduit portal (JHUB Africa), Groq, Google Gemini (optional), Telegram Bot API, Supabase (optional mirror), Render/Fly + Vercel/Netlify (free-tier hosting). AI pair-programming assistants were used during development and are disclosed in the README.

**Provenance framing (please keep in the submission).** This project was originally developed during an earlier academic hackathon context and is submitted to GenHacks 2026 after an audit-and-polish pass (rebranding, honesty labelling, documentation, verification) documented in the repository. No farmer adoption, yield, or water-saving figures are claimed; impact is framed with explicit assumptions in `docs/impact.md`.

## 3. Problem statement (short form)

Regional forecasts are tens of kilometres wide; farm decisions are hectare-scale. Around Juja and Kiambu County, mis-timed irrigation wastes pumped water ahead of localized rain, sprays wash off or drift in gusty convective weather, field workers lack WBGT-based heat guidance, and many smallholders use 2G feature phones and prefer Kiswahili. Conduit Sentinel exists to close that granularity and access gap using one well-instrumented station, open climate data, and physics-first advisory logic.

## 4. Solution overview

See README §2 ("Proposed Solution") and §3 ("Key Features"): dual-gauge QC before modelling, FAO-56 ET₀ and WBGT physics before ML, a deterministic threshold engine producing evidence-bearing advisories, and a grounded bilingual assistant with an honest offline fallback. Every layer labels its data provenance — `conduit`, `historical_surrogate`, `demo_climatology`, or `simulated` — so judges can always tell live telemetry from surrogate, demo, or simulated data.

## 5. Judging-criteria alignment

- **Impact (25%):** targets avoided irrigation pumping, avoided spray repeat costs, and worker heat-safety guidance; platform explicitly declines unmeasured impact claims and publishes assumption-explicit unit economics (`docs/impact.md`), plus the four validation milestones required before scale claims (live station validation, spatial coverage, telecom delivery, field measurement).
- **Technical execution (25%):** Medallion Parquet pipeline with idempotent ingestion; six-tier QC with dual-sensor cross-checks; five documented models (model cards included) with property-based tests; walk-forward, leakage-controlled M1 evaluation reported verbatim, including the horizon where the baseline wins; 123 passing tests; strict CORS, rate limiting, server-side-only secrets, secret-scanning hooks.
- **Creativity (25%):** honest-labelling architecture (demo/surrogate/simulated provenance surfaced end-to-end), numeric grounding gate with deterministic bilingual fallback, Simulation Studio driving the same physics/decision code paths, USSD/SMS feature-phone simulator for the last mile, and speech readout for accessibility.
- **Presentation (25%):** cohesive environmental-technology dashboard identity, verified screenshots, complete documentation set (architecture, data/ML pipelines, API reference, deployment, testing), reproducible zero-key demo, and this submission pack.

## 6. Three-minute demo video outline

Target: 2:40–3:00. Record against `scripts/start_demo.ps1|sh` with the dashboard at `http://localhost:5173/?demo=1`.

1. **0:00–0:20 — Hook.** Screen-record the Live Station page; state the problem (kilometre-scale decisions from tens-of-kilometre forecasts) and the tagline while the 3D station rig and QC-verified channel table are visible.
2. **0:20–0:50 — Data trust story.** Point at the source badge (`demo_climatology` in the recording), explain Bronze→Silver→Gold in one sentence, and highlight the dual rain-gauge cross-check (`Δ ≤ 2.0 mm`, `CROSS_FAIL`) and the sensor channel QC labels.
3. **0:50–1:20 — Water decisions.** Open the Irrigation Planner; show ET₀, Kc, soil-water balance, and the 7-day schedule with a rain-rest day; state that FAO-56 Penman-Monteith computes it from station inputs.
4. **1:20–1:50 — Risk and safety.** Show `/risk/rain` values on the Live Station card (mention `demo mode: persistence baseline` labelling and that LightGBM serves when real features exist), then the Alerts feed and a WBGT heat-stress advisory.
5. **1:50–2:20 — Simulation Studio.** Run the `sensor_fault` preset; show `CROSS_FAIL` flags and an advisory firing, then `storm`; emphasise that responses are labelled `simulated: true`.
6. **2:20–2:40 — Ask Sentinel.** Ask "Should I irrigate my maize today?" then "Je, ninaweza kumwagilia mazao leo?"; expand the "Why this advice" evidence panel; ask an out-of-scope question to show the refusal.
7. **2:40–3:00 — Close.** USSD/SMS simulator on the Farmer Dispatch page (one sentence: simulator today, Africa's Talking on the roadmap), then the honesty slide: surrogate-only ML validation, single-station scope, no field-trial claims, repository link.

Recording notes: keep the terminal visible for one `pytest -q` tail showing `123 passed`; capture at 1600×900 or larger; export ≤ 3:00.

## 7. Git commands to publish this repository

From the repository root (this workspace folder):

```bash
git add -A
git commit -m "GenHacks 2026 polish: rebrand, honesty labels, docs set, verified tests"
git remote set-url origin https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks.git
git push -u origin main
```

If the GenHacks repository is empty and this checkout has no `origin` yet:

```bash
git remote add origin https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks.git
git push -u origin main
```

After pushing, repoint hosted services per `docs/deployment.md` §4 (Render/Vercel do not follow repository renames automatically).

## 8. Pre-submission quality gates

- [x] Old-competition branding removed (README, `render.yaml`, `docs/architecture.svg`); licensing-relevant history preserved in `docs/decisions.md`.
- [x] Repository name/URL references point at the GenHacks repository.
- [x] Internal documentation links verified against the files present in `docs/`.
- [x] `pytest -q` executed: **123 passed**.
- [x] Frontend production build executed successfully (`web/`).
- [x] Backend started and core endpoints exercised in zero-key demo mode (health, observations, rain risk, irrigation, advisories, simulate, assistant).
- [x] No secrets committed (`.env` ignored; detect-secrets pre-commit hook configured; `.env.example` carries empty values only).
- [ ] Record the ≤ 3-minute demo video using Section 6.
- [ ] Add all team members on Devpost and select the Healthcare & Environmental track.
- [ ] Optional: deploy the hosted demo and paste the live URL into the Devpost submission.
