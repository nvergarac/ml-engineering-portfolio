# CLAUDE.md — ML Engineering Portfolio

Context file for Claude (claude.ai project "Plan de Capacitacion"), which reads this folder to
review my progress. Read this file first, then `HANDOFF.md`.

## Who I am and what this folder is
- Nelson Vergara: Head of Technology / Data Engineer (Azure, Microsoft Fabric), studying to become an
  ML / ML Platform Engineer. 26-week plan: 2026-12-07 to 2027-06-06.
- This folder is my study workspace and public portfolio (GitHub: `ml-engineering-portfolio`).
- Environment: Windows 11, VS Code, uv.
- Talk to me in **Spanish**. Code, comments, commits, README and ADRs in **English** (practicing for C1).

## How we work
- **Claude (claude.ai)** = tutor and coordinator: plans each week, gives exercises, reviews my work
  in this folder, keeps the plan updated in Drive. It reads this folder; it does not run my code.
- **Me (VS Code)** = I write and run every practice myself.
- Phase 1 (fundamentals, weeks 1–8): explain, give exercises and hints, review. Do NOT hand me full
  solutions unless I explicitly say "resuélvelo". I must be able to explain every line in an interview.
- Setup files, configs, templates: Claude can draft them for me.
- Be critical: challenge assumptions, flag weak evaluation (leakage, wrong metric, no baseline).

## My real level (don't assume more)
- Strong: SQL, Azure data platforms, Fabric ingestion, data quality, production discipline.
- Python: 4 years (ETL, parsers, tests), but **new to pandas/NumPy/scikit-learn**.
- No formal statistics or linear algebra. No ML models built or trained before this plan.

## Where information lives (single source of truth)
| What | Where |
|---|---|
| Professional profile, Fabric project summary | Google Drive `Claude Hub/00_Perfil/` |
| Plan decisions and status per phase | Google Drive `Claude Hub/01_Proyectos/Plan_Estudio_ML_Engineer/CONTEXTO_Plan_Estudio_ML_Engineer.md` |
| Detailed plan (schedule, projects, risks) | Claude Doc "Plan de estudio ML Engineer — Nelson Vergara" |
| Code, notebooks, synthetic data, ADRs | This folder + GitHub |
| Where I left off / next step | `HANDOFF.md` (rewritten at the end of each session) |
| Weekly learning log | `LOG.md` (append only) |
| Real company data | **Microsoft Fabric only — never here, never in Drive** |

Rule: Drive holds no code and no day-to-day detail; this folder holds no plan decisions.
`LOG.md` is not copied to Drive; at the end of each phase, one status line goes to the Drive CONTEXTO.

## Hard rules
- **Never put company data in this folder**, raw or anonymized. See `data/README.md`.
- Never commit secrets (`.env`, keys, connection strings).
- Clear notebook outputs that show data before committing.
- This folder is **not** synced with Google Drive; GitHub is the backup.

## Commands (PowerShell)
- Environment: `uv sync` · run tools with `uv run ...` · Jupyter: `uv run jupyter lab`
- Add a dependency: `uv add <pkg>` (dev: `uv add --dev <pkg>`)
- Lint: `uv run ruff check .` · Tests: `uv run pytest`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).

## Structure
- `00-foundations/` notebooks: statistics, pandas/NumPy, core ML.
- `p1-ocr-failure-prediction/` supervised classification (own model).
- `p2-cashback-anomaly-detection/` unsupervised + MLOps (MLflow, CI/CD, drift).
- `p3-merchant-product-classification/` pre-trained models: embeddings, vector search, LLM/RAG.
- `docs/adr/` technical decisions · `data/` local only, ignored by Git.
