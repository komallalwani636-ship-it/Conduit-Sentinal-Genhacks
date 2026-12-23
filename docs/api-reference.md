# API Reference — Conduit Sentinel

Base URL (local): `http://127.0.0.1:8000` · Interactive docs: `/docs` (Swagger UI provided by FastAPI).

All timestamps are UTC ISO-8601; human-facing times are rendered in `Africa/Nairobi` (EAT) by the dashboard. CORS allows only origins listed in `FRONTEND_ORIGIN` (comma-separated; wildcard entries are dropped). A per-IP sliding-window limiter returns `429` with a `Retry-After` header.

## Endpoints

### `GET /health`
Service status.
```json
{ "status": "ok", "data_last_updated_utc": "…", "storage_fallback": "local_parquet" }
```

### `GET /observations/latest`
Latest QC-flagged readings plus anomaly scoring and a 24 h history block. Response fields: `timestamp_utc`, `sensors` (per channel: `value`, `qc_flag`, `anomaly_score`, `fault_flag`; value is `null` when the flag is not `OK`), `history` (per channel, list of `{t, v}`), `data_quality_warning`, and `data_source` (`conduit` | `demo_climatology` | simulation label).

### `GET /observations?from=<ISO>&to=<ISO>`
Historical observations. Validation: `422 invalid_range` when `from > to`; `422 range_too_large` when the window exceeds 7 days.

### `GET /forecast`
Hourly cached forecast items (`temp_raw/temp_bc` + bias deltas, RH, shortwave, `precip_prob`, bias-correction flags) and a `daily` aggregation (`temp_min_c`, `temp_max_c`, `precip_prob`, `condition_text`) used by the dashboard's forecast card.

### `GET /risk/rain`
`{ "p_rain_3h", "p_rain_24h", "feature_timestamp_utc", "data_quality_warning", "model_label" }`. `model_label` is `LightGBM (trained on features.parquet)` only when a real Gold file trained the model, otherwise `demo mode: persistence baseline`. Returns `503 insufficient_data` when no features are available.

### `GET /irrigation?crop=<crop>&stage=<initial|mid|late>`
FAO-56 ET₀, water balance, Kc, irrigation requirement/action (EAT-anchored), 7-day `plan_mm` and `daily_schedule` (per-day ET₀, ETc demand, forecast rain, dosage or rain-rest action), and `substituted_fields` listing any Open-Meteo substitutions.

### `GET /advisories`
Active advisories sorted newest-first; each item: `id`, `type` (`rain_risk` | `irrigation` | `heat_stress`), `severity` (`info` | `watch` | `warning`), `location`, `valid_from`/`valid_until` (UTC ISO), `action`, `reason`, `evidence`.

### `POST /assistant`
Request body: `{ "question": string, "simulation_context": optional }` (the frontend supplies `simulation_context` while a scenario is active). Empty/whitespace questions return `422 invalid_question`.
Response fields: `answer`, `response_type` (`llm` | `agent` | `templated` | `refusal`), `language_fallback`, `timeout_fallback`, `grounding_fallback`, `grounded`, `refused`, `ungrounded_numbers`, `evidence[]`, `tool_calls[]` (endpoint + called-at timestamps).
Client-supplied API keys are never accepted — a legacy request field carrying one is rejected.

### `GET /simulate/scenarios`
Documented presets from `config/scenarios.json` (`normal`, `storm`, `heatwave`, `drought`, `sensor_fault`), each with label, description, and physical parameter values.

### `POST /simulate`
Request body: optional `scenario` plus any of `temp_c`, `rh_pct`, `solar_wm2`, `wind_ms`, `rain_gauge_1_mm`, `rain_gauge_2_mm`, `pressure_hpa`, `crop`, `stage`.
Runs the same QC range checks, dual-gauge cross-check, FAO-56 ET₀, WBGT classification, and decision-engine evaluation as the live path, and returns `simulated: true` with `data_source: "simulation"`, QC flags, model outputs, advisories, and the resolved scenario label.

## Error semantics

| Status | Meaning |
| :--- | :--- |
| 403 `cors_denied` | Request `Origin` not in `FRONTEND_ORIGIN` allowlist |
| 422 | Input validation failures (ranges, empty questions) |
| 429 `rate_limited` | Per-IP sliding window exceeded; honour `Retry-After` |
| 503 `insufficient_data` | Rain-risk inference has no feature row available |
