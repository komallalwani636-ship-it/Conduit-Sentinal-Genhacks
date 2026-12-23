# Data Pipeline — Conduit Sentinel

Medallion pipeline: **Bronze → Silver → Gold**, all layers stored as Parquet under `data/`.

## Bronze (raw, append-only)

- Writers: `src/ingest/bronze.py` helpers used by the collectors.
- Files: `data/bronze/<source>_<UTCstamp>.parquet` (e.g. `conduit_20240615T143022Z.parquet`).
- Guarantees: existing Bronze files are never overwritten; ingestion is idempotent through timestamp deduplication — intra-batch, and cross-run against persisted `conduit_*.parquet` files.
- Sources collected by `src/ingest/scheduler.py::run_all`:
  - **Conduit portal** (`src/ingest/conduit.py`): REST → CSV → page-scrape priority; requires `CONDUIT_EMAIL`/`CONDUIT_PASSWORD`; `CONDUIT_DEMO=1` substitutes labelled `demo_climatology` records so the pipeline can be exercised without credentials.
  - **Open-Meteo** (`src/ingest/openmeteo.py`): hourly forecast plus ERA5 archive pulls for the fixed station coordinates; retry/backoff via `http_retry.py`.
  - **NASA POWER** (`src/ingest/nasa_power.py`): daily climatology used mainly as radiation supervision and historical surrogate.
- Provenance artefact: `data/bronze/jkuat_openmeteo_archive.meta.json` records the ERA5 `historical_surrogate` fetch (17,520 hourly rows, 2024-12-01 → 2026-11-30) with explicit `not_conduit_station_data: true`.

## Silver (QC-flagged observations)

- Producer: `src/processing/qc.py::QCModule.process_batch` over `BronzeRecord` rows.
- Flags with priority `MISSING > RANGE_FAIL > CROSS_FAIL > SPIKE > FLATLINE > OK`:
  - physical bounds per channel (`src/constants.py::RANGE_BOUNDS`),
  - dual rain-gauge cross-check (`RAIN_GAUGE_CROSS_MM = 2.0 mm`) and temperature pair check (`TEMP_CROSS_C = 5.0 °C`),
  - spike (>`5σ` vs 30-minute rolling median) and flatline (<`0.01` change over ≥10 readings).
- Output columns are the station channels listed in `src/constants.py::SENSOR_COLUMNS`, plus per-sensor QC flags and a `data_source` label.

## Gold (model-ready features)

- Producer: `src/processing/features.py::FeatureEngineer.transform(silver_df, openmeteo_bronze)`.
- Feature set (also mirrored in `src/constants.py::CONDUIT_FEATURE_COLS` / `OM_FEATURE_COLS`): pressure tendencies (1/3/6 h), rolling rain (1/3/24 h), humidity/temperature deltas, wind-gust ratio, cyclical hour encodings, plus the Open-Meteo join (`om_temp`, `om_rh`, `om_precip_prob`, `om_sw_rad`).
- Bias correction: 30-day rolling mean deltas produce `om_*_bc` columns with `bias_correction_insufficient_data` / `bias_correction_partial_window` flags (a <7-day overlap is flagged insufficient).
- Output: `data/gold/features.parquet`.

## Serving integration

`src/api/store.py` reads the newest Silver file and `data/gold/features.parquet` at startup. When either is absent it builds deterministic, labelled `demo_climatology` data through `src/demo_data.py` (5-minute cadence climatological diurnal cycle) so the API and dashboard work end-to-end with zero credentials while never presenting synthetic rows as station telemetry.

## Optional Supabase mirror

When `SUPABASE_URL`/`SUPABASE_KEY` are present, `src/ingest/scheduler.py::upsert_supabase` mirrors collected rows into an `observations` table keyed on `(source, timestamp_utc)`. Failures are logged and ignored — Parquet remains authoritative.

## Reproduction commands

```bash
python -m src.ingest.scheduler   # run all collectors (needs creds, or CONDUIT_DEMO=1)
python -m src.pipeline           # Bronze → Silver → Gold batch job
python scripts/fetch_historical_surrogate.py   # re-download the labelled ERA5 archive
```

## Current limitations

1. Sampling cadence and missing-data percentages per station channel remain `TBD` in `docs/data-dictionary.md` until live portal history is captured.
2. Cross-run deduplication reads only persisted `conduit_*.parquet` files; Open-Meteo/NASA dedup lives in their collectors.
3. There is no scheduled workflow in CI — ingestion is an on-demand command (see `docs/decisions.md`, ADR-010 addendum).
