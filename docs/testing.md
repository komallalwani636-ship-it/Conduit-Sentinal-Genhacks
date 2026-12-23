# Testing — Conduit Sentinel

## Backend suite

```bash
pip install -r requirements.txt
pytest -q                      # from the repository root
```

The suite spans API behaviour, QC, feature engineering, decision thresholds, ingestion, collectors, Telegram dispatch, model properties, and assistant grounding/security:

- `tests/test_api.py` — health, core GET endpoints, history inclusion, observation range validation, assistant endpoint.
- `tests/test_qc.py`, `tests/test_features.py` — QC completeness/exclusivity/idempotence; leakage invariants, rolling-window metamorphic checks, bias-correction idempotence.
- `tests/test_decision.py` — rain tier boundaries, irrigation/heat rules, evidence integrity, severity monotonicity.
- `tests/test_models/` — property tests for M1 (baseline boundaries, probability ranges, monotonicity), M2 (gauge-cross boundaries, score range, idempotence), M3 (physical range, monotonicity, adversarial inputs), M4 (ET₀ boundaries/determinism, water-balance closure), M5 (exact WBGT classification boundaries).
- `tests/test_llm.py`, `tests/test_grounding_and_swahili.py` — numeric grounding accept/reject, out-of-scope refusals, conservative pesticide wording, Kiswahili templates.
- `tests/test_security_and_robustness.py` — strict CORS (no wildcard with credentials), rate limiting with `Retry-After`, bad assistant inputs, client-key rejection, `/simulate` external-config usage and simulated labelling, dual-gauge QC, deterministic zero-key demo `/risk/rain`.
- `tests/test_ingest.py`, `tests/test_conduit_collector.py`, `tests/test_telegram.py` — collector retry behaviour, access-mode priority, deduplication, env-var validation, coordinates contract, data-dictionary updates, Telegram cooldown/dedup.

Hypothesis runs under the `ci` profile (see `tests/conftest.py`). Verified pass counts for this submission are recorded in the README badges and were produced by an actual `pytest -q` run — stale counts are corrected rather than carried forward.

## Evaluation scripts (offline, reproducible)

```bash
python scripts/fetch_historical_surrogate.py   # download the labelled ERA5 surrogate archive
python scripts/evaluate_rain_risk.py           # regenerate docs/validation_metrics.json metrics
python scripts/evaluate_assistant.py           # 36-prompt bilingual responsible-AI eval (zero keys)
```

## Frontend build check

```bash
cd web
npm ci
npm run build        # TypeScript + Vite production build must succeed
```

There is no frontend unit-test runner in this repository; the build (type-check + bundling) plus manual verification of the dashboard pages is the current frontend gate.

## CI

`.github/workflows/ci.yml` runs `ruff` + `black --check` on `src/` and `tests/`, then installs `requirements.txt` and runs `pytest tests/ -v --tb=short` on Python 3.11. A deploy job (main-branch pushes only) can trigger Render/Vercel when repository secrets are configured; otherwise it verifies the frontend build and skips deployment.

## Manual verification checklist (used for this submission)

1. Backend starts with zero keys: `python -m uvicorn src.api.main:app --port 8000`.
2. `GET /health`, `/observations/latest`, `/risk/rain`, `/irrigation`, `/advisories`, `/forecast` all return 200 in demo mode with labelled `data_source`/`model_label`.
3. `POST /simulate` with `sensor_fault` returns `CROSS_FAIL` flags and labelled `simulated: true`.
4. `POST /assistant` answers an irrigation question offline (deterministic engine) and refuses an out-of-scope prompt.
5. `GET /observations?from=&to=` returns `422` for an inverted or >7-day range.
6. Frontend `npm run build` succeeds and the dashboard pages render from the running API.
