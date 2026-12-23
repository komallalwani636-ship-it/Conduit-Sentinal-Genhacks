# Deployment — Conduit Sentinel

Conduit Sentinel runs with **zero paid services and zero required API keys**: demo climatology plus the deterministic Ask Sentinel engine cover the full experience. Optional keys only add live station ingestion, cloud LLM answers, and Telegram delivery.

## 1. Local (fresh clone)

```bash
git clone https://github.com/komallalwani636-ship-it/Conduit-Sentinal-Genhacks.git
cd Conduit-Sentinal-Genhacks
python -m venv .venv && .venv\Scripts\Activate.ps1    # or: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env                                # optional; cp on macOS/Linux
copy web\.env.example web\.env

python -m uvicorn src.api.main:app --host 127.0.0.1 --port 8000   # terminal 1
cd web && npm install && npm run dev                             # terminal 2
```

Dashboard: `http://localhost:5173/?demo=1` · API docs: `http://127.0.0.1:8000/docs`

One-command alternatives: `bash scripts/start_demo.sh` (or `.\scripts\start_demo.ps1`) and `docker compose up --build`.

## 2. Environment variables

Root `.env` (backend) — all optional unless noted:

| Variable | Purpose | Required |
| :--- | :--- | :--- |
| `CONDUIT_EMAIL` / `CONDUIT_PASSWORD` | Live Conduit portal ingestion | For live station data only |
| `CONDUIT_DEMO` | Set `1` to ingest labelled demo climatology | No |
| `CONDUIT_ACCESS_MODE` | Force `REST_API` / `CSV_EXPORT` / `PAGE_SCRAPE` | No |
| `GROQ_API_KEY` / `GEMINI_API_KEY` | Optional cloud LLM tier for Ask Sentinel (server-side only) | No |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Telegram advisory delivery | No |
| `SUPABASE_URL` / `SUPABASE_KEY` | Optional database mirror; Parquet remains the source of truth | No |
| `HF_TOKEN` | Reserved; currently unused by any code path | No |
| `FRONTEND_ORIGIN` | Comma-separated CORS allowlist of deployed dashboard origins | Yes for hosted deploys |
| `M2_WINDOW_HOURS` | Anomaly rolling window (1–168; default 24) | No |

`web/.env` (frontend): `VITE_API_URL` — backend base URL consumed by the Vite build (e.g. `https://<your-api>.onrender.com`).

## 3. Hosted deployment (free tier)

### Backend — Render (Docker)

1. Create a Web Service from the GitHub repo; runtime **Docker** (uses the root `Dockerfile`, which ships `src/`, `config/`, `docs/`, `models/`, `data/`).
2. Health check path: `/health`.
3. Environment: set `FRONTEND_ORIGIN` to the deployed dashboard origin. `render.yaml` ships an **example** value (`https://conduit-sentinel-genhacks.vercel.app`) — replace it with the origin your dashboard project actually receives, or set the variable in the Render dashboard instead of relying on the file.
4. Optional keys as in the table above.

Fly.io alternative: `fly launch --dockerfile Dockerfile --no-deploy && fly secrets set FRONTEND_ORIGIN=… && fly deploy`.

### Frontend — Vercel or Netlify

- **Vercel:** import the repo, Root Directory `web`, build `npm run build`, output `dist`; set `VITE_API_URL`; after the first deploy, copy the generated origin back into the backend's `FRONTEND_ORIGIN`.
- **Netlify:** base `web`, build `npm run build`, publish `web/dist`; same environment variable.

### CI-driven deploys

`.github/workflows/ci.yml` can trigger Render (deploy hook + `/health` polling) and Vercel (prebuilt production deploy) after lint + tests pass on `main`, gated on the repository secrets `RENDER_DEPLOY_HOOK_URL`, `RENDER_SERVICE_URL`, `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`. Without the secrets the job verifies the frontend build and skips deployment.

## 4. Repointing the deployment to the GenHacks repository

Renaming or forking the repository does **not** update external services automatically. After pushing this repository to `komallalwani636-ship-it/Conduit-Sentinal-Genhacks`:

1. In Render, disconnect the old repo connection and connect the new repository (or create a fresh service using the same settings above); re-enter `FRONTEND_ORIGIN` and optional secrets.
2. In Vercel/Netlify, import or reconnect the new repository with Root Directory `web` and re-add `VITE_API_URL`.
3. Copy the new dashboard origin into `FRONTEND_ORIGIN` on the backend and redeploy so CORS accepts it.
4. If GitHub Actions deploys are desired, populate the repository secrets listed above.

## 5. Cold-start behaviour

Free-tier API hosting sleeps after inactivity (~15 minutes on Render free); the first request after idle may take ~30 s. The dashboard shows an explicit OFFLINE banner and falls back to its cached snapshot with `?demo=1`, and never presents cached values as live telemetry.
