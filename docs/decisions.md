# Architecture Decision Records — Conduit Sentinel

**Purpose:** Canonical log of key architectural decisions. Each entry records the context, the decision taken, and the rationale. This file also serves as the project's cost-risk register: any external service with potential monetary cost must be documented here before use (Requirement 2.7).

**How to add a new entry:**
1. Copy the ADR template below.
2. Assign the next sequential ADR number.
3. Fill in all fields. Any `Cost Risk` above `None` requires written team confirmation before the service is added to `requirements.txt` or any workflow file.
4. Open a pull request referencing this file and the ADR number.

---

## Free-Tier Compliance Statement

Every external service, API, and hosting platform used must operate entirely within its free tier. No team member may add a paid plan, upgrade an account, or incur billable usage without unanimous written team agreement documented in this file.

As of 2025-07-14, all services catalogued below were reviewed and confirmed to carry **zero monetary cost risk** within the expected usage envelope. A subsequent review on 2026-12-23 confirmed no changes to free-tier status.

---

## ADR Template

```
### ADR-XXX — [Service / Decision Name]

- **Date:** YYYY-MM-DD
- **Status:** Accepted | Superseded by ADR-YYY | Deprecated
- **Decided by:** [Name / role]

#### Context
[Why this decision needed to be made]

#### Decision
[What was decided]

#### Free-Tier Limits
[Exact limits as published by the provider]

#### Cost Risk
[None | Low | Medium | High] — [Explanation]

#### API Key Required
[Yes — obtain from: … | No]

#### Consequences
[What changes as a result; any constraints imposed]
```

---

## External Service Registry

---

### ADR-001 — Supabase (Postgres Serving Database)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
The project needs a hosted relational database that the API server and ingestion pipeline can write to and read from without managing infrastructure. Supabase provides a fully managed Postgres instance with a generous free tier suitable for a hackathon-scale workload.

#### Decision
Use Supabase Free (Hobby) plan as the **optional** hosted serving database. The serving store in `src/api/store.py` treats **local Parquet (`data/silver`, `data/gold`) as the source of truth**, with `src/ingest/scheduler.py` performing a best-effort Supabase upsert when `SUPABASE_URL`/`SUPABASE_KEY` are set. The platform runs fully without Supabase.

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Database storage | 500 MB |
| Bandwidth (egress) | 2 GB / month |
| Projects | 2 active |
| Pausing | Project paused after 1 week of inactivity |

#### Cost Risk
**None** — expected data volume (hourly readings for one station) will remain well under 500 MB.

#### API Key Required
**Yes.** `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` — see `.env.example`.

#### Consequences
Inactivity pause means the API must handle Supabase reconnection gracefully on cold start. Supabase is optional; removing `SUPABASE_URL`/`SUPABASE_KEY` disables it without affecting any other functionality.

---

### ADR-002 — Open-Meteo (Weather Forecast + ERA5 Reanalysis)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
The project requires 7-day hourly weather forecasts and ERA5 reanalysis data for the JKUAT station coordinates. Open-Meteo provides both via a single REST API with no key for non-commercial use.

#### Decision
Use the Open-Meteo free API (`api.open-meteo.com`) for hourly forecasts and the ERA5 reanalysis endpoint (`archive-api.open-meteo.com`). Requests are made at most once per hour per the ingestion scheduler.

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Requests | Unlimited for non-commercial use |
| Practical rate limit | ~10,000 requests / day |
| Commercial use | **Not permitted on free tier** |

#### ⚠️ Non-Commercial Use Constraint
Open-Meteo's free tier is restricted to non-commercial use. This project is a non-commercial academic submission. Any future commercialisation must obtain a commercial licence before continued use. The `Open_Meteo_Collector` source code includes a comment citing this constraint.

#### Cost Risk
**None** — one request per hour is well within limits.

#### API Key Required
**No.**

#### Consequences
Usage must remain non-commercial. If rate limits are hit, the collector implements backoff per `src/ingest/http_retry.py`.

---

### ADR-003 — NASA POWER (Historical Daily Meteorological Data)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
NASA POWER provides free daily historical meteorological records going back to 1981, used as a training surrogate for M1–M5 models and as radiation supervision labels for M3.

#### Decision
Use the NASA POWER REST API (`power.larc.nasa.gov/api`). Data is fetched only for date ranges not already present in the Bronze Layer (idempotent backfill).

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Access | Public API — no registration required |
| Rate limits | Reasonable use; no hard limit published |
| Data coverage | 1981–present |
| Commercial use | Permitted (US government open data) |

#### Cost Risk
**None** — public US government dataset, no fees.

#### API Key Required
**No.**

#### Consequences
Daily granularity only; cannot replace sub-daily Conduit readings. Used as historical training surrogate and radiation supervision labels. Data credited per NASA open-data guidelines.

---

### ADR-004 — Google Gemini API via AI Studio (LLM — secondary provider)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
The project requires an LLM to power the Ask Sentinel assistant. Google Gemini 1.5 Flash via AI Studio provides a substantial free tier.

#### Decision
Use the Google Gemini API (`generativelanguage.googleapis.com`) as the **second-attempted** cloud LLM provider (Groq is attempted first — see ADR-005). Function-calling is used so the model retrieves real values from backend endpoints rather than generating them.

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Requests per minute | 15 RPM |
| Tokens per day | 1,000,000 |
| Requests per day | 1,500 |

#### Cost Risk
**None** — well within free-tier limits for a single-station demo.

#### API Key Required
**Yes.** `GEMINI_API_KEY` from [Google AI Studio](https://aistudio.google.com/) — see `.env.example`. Do not use a Vertex AI key (that path is paid).

#### Consequences
Low RPM cap (15). The assistant implements provider fallback: Groq first → Gemini second → deterministic offline engine. Both providers use OpenAI-compatible function-calling syntax.

---

### ADR-005 — Groq (LLM — primary cloud provider)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
Groq provides fast inference on open-weight models with a generous free tier and is used as the first-attempted cloud LLM provider, before Gemini.

#### Decision
Use the Groq API (`api.groq.com`) as the **first-attempted** cloud LLM provider. Provider order in `src/llm/explainer.py`: Groq → Gemini → deterministic offline engine.

`HF_TOKEN` is listed in `.env.example` as a reserved variable but is not exercised by any current code path. Model documentation lives in-repo under `models/*/model_card.md`.

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Requests per day | 14,400 |
| Tokens per minute | 500,000 |

#### Cost Risk
**None** — well within free-tier limits.

#### API Key Required
**Yes.** `GROQ_API_KEY` from [console.groq.com](https://console.groq.com) — see `.env.example`.

#### Consequences
High throughput means low latency even under burst load. If Groq returns HTTP 429, the assistant falls back to Gemini, then to the deterministic offline engine.

---

### ADR-006 — Telegram Bot API (Alert Delivery)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
Farmers and campus users need push alerts for heavy rain, heat stress, and irrigation advisories without installing a custom app. Telegram Bot API is free and widely used in Kenya.

#### Decision
Use the Telegram Bot API (`api.telegram.org`) to deliver de-duplicated advisory alerts to subscribed chat IDs via `src/alerts/telegram.py`.

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Bot creation | Free via @BotFather |
| Message sending | Free; soft limit ~30 messages/second to different chats |

#### Cost Risk
**None** — alert volume is negligible relative to Telegram's limits.

#### API Key Required
**Yes.** `TELEGRAM_BOT_TOKEN` via @BotFather — see `.env.example`.

#### Consequences
Telegram is a third-party service; outages are outside the team's control. The dispatcher deduplicates on `advisory.id` to prevent re-sending.

---

### ADR-007 — Hugging Face Hub (Model Registry)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
Trained ML model artefacts and large Parquet datasets cannot be stored efficiently in the GitHub repository. Hugging Face Hub provides free hosting for public repositories.

#### Decision
Use Hugging Face Hub as the model registry. `HF_TOKEN` is listed in `.env.example` as a reserved variable for future push operations; model documentation currently lives in-repo under `models/*/model_card.md`. No artefacts are currently pushed to HF Hub by any code path.

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Public repositories | Unlimited |
| Git LFS storage | 10 GB per repository |
| Download bandwidth | Unlimited for public repos |

#### Cost Risk
**None.**

#### API Key Required
**Yes (for push only).** `HF_TOKEN` from [huggingface.co](https://huggingface.co) → Settings → Access Tokens.

#### Consequences
Only model weights and anonymised datasets should be pushed. Do not push files containing secrets or private sensor data.

---

### ADR-008 — Render (API Hosting)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
The FastAPI application needs a publicly accessible HTTPS endpoint. Render's free web service tier provides this without a credit card for low-traffic projects.

#### Decision
Deploy the FastAPI application to Render's free web service tier using Docker (`render.yaml`, `Dockerfile`).

Hosted API: `https://conduit-sentinel-api-whny.onrender.com`

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| RAM | 512 MB |
| Inactivity sleep | After 15 minutes of no inbound requests |
| Wake-up latency | ~30 seconds cold start |
| Monthly hours | 750 hours / month |
| Bandwidth | 100 GB / month |

#### Cost Risk
**None** — evaluation window is days, not months. Cold start is acceptable for a demo.

#### API Key Required
**No.** Deployment via GitHub integration. Set required environment variables in Render Dashboard → Environment.

#### Consequences
The 15-minute sleep means the first request after idle is slow. The dashboard shows an OFFLINE banner and falls back to cached demo data. `FRONTEND_ORIGIN` must be set to `https://conduit-sentinel-genhacks.vercel.app` in Render's environment settings for CORS to work correctly.

---

### ADR-009 — Vercel (Frontend Hosting)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
The React + Vite dashboard needs a CDN-backed static host with automatic HTTPS. Vercel Hobby integrates directly with GitHub and handles Vite builds natively.

#### Decision
Deploy the `web/` frontend to Vercel Hobby.

Hosted dashboard: `https://conduit-sentinel-genhacks.vercel.app`

Build config: Root Directory `web`, build command `npm run build`, output directory `dist`.  
Environment variable: `VITE_API_URL=https://conduit-sentinel-api-whny.onrender.com`

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Bandwidth | 100 GB / month |
| Deployments | Unlimited |
| Build minutes | 6,000 / month |
| Commercial use | Not permitted on Hobby plan |

#### Cost Risk
**None** — single-station dashboard generates negligible bandwidth.

#### API Key Required
**No.** Deployment via GitHub integration.

#### Consequences
Vercel Hobby is for personal/non-commercial use. `VITE_API_URL` must be set in Vercel Dashboard → Project → Settings → Environment Variables.

---

### ADR-010 — GitHub Actions (CI/CD)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
The project uses GitHub Actions for CI: running `ruff`, `black --check`, and `pytest` on every push and pull request to `main`.

#### Decision
Use GitHub Actions with the repository hosted on a public GitHub repository. The workflow is at `.github/workflows/ci.yml`.

A scheduled ingestion workflow (`ingest.yml`) is not currently present. Ingestion runs via `python -m src.ingest.scheduler` locally or on-demand.

#### Free-Tier Limits
| Resource | Free-Tier Allowance |
|---|---|
| Minutes (public repos) | Unlimited |
| Concurrent jobs | 20 |

#### Cost Risk
**None** — public repository, unlimited minutes.

#### API Key Required
**No.** Uses built-in `GITHUB_TOKEN`. External service secrets are stored as repository secrets.

#### Consequences
Repository must remain public to retain unlimited minutes. The ingestion pipeline is idempotent so any manually triggered run does not cause data gaps.

---

### ADR-011 — OpenStreetMap + Leaflet (Map Tiles)

- **Date:** 2025-07-14
- **Status:** Accepted
- **Decided by:** Project team

#### Context
The dashboard displays a Leaflet map with advisory markers centred on the JKUAT station. OpenStreetMap tile server provides this at no cost.

#### Decision
Use Leaflet.js with the OpenStreetMap tile server (`https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`). The `© OpenStreetMap contributors` attribution must remain visible at all times.

#### Free-Tier Limits
Tile usage policy: non-commercial, low-volume use with attribution. No hard rate limit for compliant use.

#### ⚠️ Non-Commercial Use Constraint
OpenStreetMap tile usage policy permits use by non-commercial projects with proper attribution. Any commercialisation requires switching to a commercial tile provider.

#### Cost Risk
**None.**

#### API Key Required
**No.**

#### Consequences
The Leaflet attribution control must not be removed or hidden.

---

### ADR-012 — Conduit Portal Access (conduit.jhubafrica.com)

- **Date:** 2025-07-14
- **Status:** Accepted (conditional — API preferred)
- **Decided by:** Project team

#### Context
The JHUB Africa Conduit portal exposes JKUAT weather-station sensor readings. The team determined the lawful access method before writing any collection code.

#### Decision
**API endpoint or CSV export is the preferred and first-attempted access method.** Access mode priority: `REST_API` → `CSV_EXPORT` → `PAGE_SCRAPE`.

Page scraping is a permitted fallback only if no documented API or CSV export endpoint is accessible. The scraper respects `robots.txt` and introduces a minimum 5-second delay between requests. This use is non-commercial, academic, and attributable.

This determination must be revisited if JHUB Africa publishes Terms of Service prohibiting scraping, provides an official API, or if the project moves beyond the academic context.

#### Cost Risk
**None.**

#### API Key Required
**Yes — portal credentials required.** `CONDUIT_EMAIL` and `CONDUIT_PASSWORD` — see `.env.example`.

#### Consequences
The `Conduit_Collector` source code includes a ToS comment citing this ADR (ADR-012). If JHUB Africa requests cessation of scraping, the collector must be disabled immediately and this ADR updated to `Status: Superseded`.

---

## Open-Meteo Non-Commercial Acknowledgement

The Conduit Sentinel project uses Open-Meteo data exclusively for non-commercial, academic use. The team acknowledges that:

1. Open-Meteo's free API tier is restricted to non-commercial use.
2. This project qualifies as non-commercial use.
3. Any commercialisation would require obtaining a commercial licence from Open-Meteo prior to continued use.
4. The `Open_Meteo_Collector` source code includes a comment citing this constraint.

---

## GenHacks 2026 Updates

The following improvements are verifiable in the repository and were applied during the GenHacks 2026 preparation pass:

| Item | Location | Description |
|---|---|---|
| Deployment URLs confirmed | `render.yaml`, `docs/deployment.md` | Backend: `https://conduit-sentinel-api-whny.onrender.com`; Frontend: `https://conduit-sentinel-genhacks.vercel.app` |
| ADR-009 Vercel URL updated | ADR-009 above | Confirmed hosted dashboard URL added |
| ADR-008 render.yaml branding fixed | `render.yaml` | Removed stale placeholder URL, set correct `FRONTEND_ORIGIN` |
| Documentation set completed | `docs/` | Added `api-reference.md`, `architecture.md`, `data-pipeline.md`, `deployment.md`, `genhacks-submission-checklist.md`, `ml-pipeline.md`, `technical-overview.md`, `testing.md` |
| Generated files removed | Repository root | All `__pycache__/`, `.pyc`, and `.pytest_cache/` removed; `.gitignore` updated to prevent recurrence |

No application logic, model weights, or existing ADR decisions were changed. All original decision dates are preserved.

---

## Future Cost Escalation Path

| Component | Free-Tier Limit Hit | Recommended Upgrade | Estimated Cost |
|---|---|---|---|
| **Supabase** | >500 MB storage or >2 GB/month egress | Supabase Pro ($25/month) | ~$25/month |
| **Open-Meteo** | Commercial use | Commercial licence (contact sales) | Contact Open-Meteo |
| **Render (API host)** | Sleep latency unacceptable or >512 MB RAM | Render Starter ($7/month) | ~$7/month |
| **Vercel (frontend)** | Commercial use or team >1 | Vercel Pro ($20/month/user) | ~$20/month/user |
| **Google Gemini** | >15 RPM or >1M tokens/day | Vertex AI pay-as-you-go | Usage-based |
| **Groq** | >14,400 req/day | Groq paid plan | Usage-based |
| **Hugging Face Hub** | >10 GB LFS | Hugging Face PRO ($9/month) | ~$9/month+ |
| **GitHub Actions** | Private repo >2,000 min/month | GitHub Team ($4/user/month) | ~$4/user/month |
| **OpenStreetMap tiles** | Commercial use | Stadia Maps or Mapbox | ~$25/month+ |

Minimum viable paid stack (post-hackathon MVP): approximately **$56–$90/month** before LLM token costs.

---

*ADRs 001–012 and the free-tier compliance review were originally completed on 2025-07-14. The GenHacks 2026 Updates section was added on 2026-12-23. All original decision dates are preserved as written.*
