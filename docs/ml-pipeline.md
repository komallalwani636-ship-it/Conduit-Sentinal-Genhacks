# ML Pipeline — Conduit Sentinel

Five models (M1–M5), each documented by a model card under `models/<model>/model_card.md` and covered by tests under `tests/test_models/`. Physics-first: QC-flagged observations feed deterministic agronomic calculations, and the single learned classifier (M1) is trained only on real Gold features.

## M1 — Rain risk (`src/models/rain_risk.py`)

- **Serving path:** `AppStore` calls `RainRiskModel.train(gold)` only when a real `data/gold/features.parquet` exists; otherwise it serves the deterministic baseline `max(clip(rain_3h / 5.0, 0, 1), om_precip_prob)` labelled `demo mode: persistence baseline`. Synthetic demo rows are never used for training.
- **Model:** monotone-constrained LightGBM (`n_estimators=40`, `learning_rate=0.1`, `max_depth=3`, monotone `+1` on `rain_3h`, `random_state=42`) predicting `p_rain_3h` and `p_rain_24h`.
- **Offline evaluation:** 5-fold expanding-window walk-forward on the labelled Open-Meteo ERA5 `historical_surrogate` archive (17,520 hourly rows; `om_precip_prob` masked to prevent leakage). Reproduce with `python scripts/fetch_historical_surrogate.py` then `python scripts/evaluate_rain_risk.py`; metrics live in [`validation_report.md`](validation_report.md) / [`validation_metrics.json`](validation_metrics.json).
- **Headline results (reported verbatim):** 3 h PR-AUC 0.4127 vs persistence 0.3147 (Brier 0.0544 vs 0.0638); 24 h PR-AUC 0.2603 **vs persistence 0.3494** (Brier 0.0590 vs 0.0697) — on the 24 h horizon the persistence baseline currently wins, and the platform says so.

## M2 — Anomaly detection (`src/models/anomaly.py`)

- Rolling z-score (window `M2_WINDOW_HOURS`, default 24, clamped 1–168) blended 60/40 with an Isolation Forest fitted on the available temperature history (≥10 points required).
- `fault_flag` fires at score ≥ 0.5 or when the dual rain gauges diverge beyond `RAIN_GAUGE_CROSS_MM`.

## M3 — Radiation calibration (`src/models/radiation_cal.py`)

- Maps SI1145 visible/IR/UV indices (raw indices, not W/m²) to shortwave radiation using a non-negative Ridge baseline with NASA POWER `ALLSKY_SFC_SW_DWN` labels (Open-Meteo shortwave as the alternate label source).
- Flagged/absent radiation channels fall back to Open-Meteo hourly shortwave and record `radiation_source = open_meteo_fallback`. Output is clamped to ≥0 and, in daylight, ≤1400 W/m².

## M4 — ET₀ and water balance (`src/models/et0.py`)

- FAO-56 Penman-Monteith reference evapotranspiration from station inputs (temperature, humidity, wind at 2 m, pressure, solar irradiance) with `pvlib`-aligned psychrometric support.
- Crop-coefficient table (`DEFAULT_KC`) for maize, beans, pasture, cabbage, potatoes, coffee, tomatoes, bananas across initial/mid/late stages; ETc = Kc · ET₀.
- Maintains a running soil-water balance with rain recharge and produces a 7-day irrigation schedule with rain-hold logic (zero-dosage "rain rest" days). Missing sensor inputs are substituted from Open-Meteo and reported through `substituted_fields`.

## M5 — Heat stress (`src/models/heat.py`)

- WBGT classification: Low <28 °C, Moderate 28–<32 °C, High 32–<35 °C, Extreme ≥35 °C.
- When the WBGT channel is flagged, WBGT is estimated via the Bernard simplified formula from temperature and humidity.

## Decision layer (`src/decision/rules.py`)

Advisory thresholds (tuned on the ERA5 surrogate sweep and requiring re-validation on live gauge data):

| Advisory | Severity tiers |
| :--- | :--- |
| `rain_risk` | warning ≥ 0.50 (3 h), watch ≥ 0.30 (3 h), info when `p_rain_24h > 0.50` and 3 h risk < 0.30 |
| `irrigation` | watch when soil-water balance < −20 mm (dosage derived from the deficit and Kc) |
| `heat_stress` | warning for High/Extreme WBGT (shade/hydration/no-fieldwork window 10:00–15:00 EAT), info for Low/Moderate |

Every `Advisory` carries `type`, `severity`, `location`, EAT-bounded validity window, `action`, `reason`, and an `evidence` payload containing the firing thresholds and observation timestamp.

## Assistant layer (`src/llm/explainer.py`)

- Tools-first: `get_observations_latest`, `get_rain_risk`, `get_irrigation`, `get_advisories`, `get_forecast` are invoked before any generation.
- Cloud providers are optional and server-side only: Groq is attempted first (model ladder `openai/gpt-oss-20b` → `qwen/qwen3.8-27b` → `openai/gpt-oss-120b` → `llama-3.1-8b-instant`), then Gemini (`models/gemini-3.8-flash` → `models/gemini-3.6-flash` → `models/gemini-3.1-flash-lite`).
- Guardrails: numeric grounding verification (`verify_numeric_grounding`, ±0.15 tolerance after stripping structural tokens), out-of-scope refusal, Kiswahili language detection with fallback, conservative pesticide wording, and a deterministic bilingual agro-engine as the terminal fallback.

## Evaluation artefacts

- `docs/validation_report.md` + `docs/validation_metrics.json` — M1 walk-forward metrics, threshold sweeps, onset lead-time tables.
- `docs/responsible_ai.md` — 36-prompt EN/Kiswahili responsible-AI evaluation of the assistant (deterministic engine plus simulated adversarial LLM outputs), reproduced by `python scripts/evaluate_assistant.py`.
- Model cards — `models/m1_rain_risk/…` through `models/m5_heat/…`.
