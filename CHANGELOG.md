# Changelog

All notable changes to **Trend Pulse** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Bug Fixes & Type Safety
- **Runtime `TypeError` Fixes & Guards:**
  - Added missing `metadata` field to `DBResponse` (`InsightEngine/tools/search.py`) so `analyze_sentiment` no longer raises `TypeError`.
  - Added safe `result.get('title')` string guards before `[:50]` slicing across `InsightEngine/agent.py`, `MediaEngine/agent.py`, and `QueryEngine/agent.py`, and guarded `None` returns from `extract_node_content()` in `ForumEngine/monitor.py`.
- **Type Annotations & Ruff Cleanups:**
  - Fixed inaccurate return/parameter type annotations in `ForumEngine/monitor.py`, `InsightEngine/utils/db.py`, `MediaEngine/agent.py`, `ReportEngine/agent.py`, `ReportEngine/nodes/chapter_generation_node.py`, and `ReportEngine/renderers/html_renderer.py`.
  - Removed 26 hidden zero-width spaces (`\u200b`), duplicate imports (`F811`), duplicate set items (`B033`), misleading `.strip()` character classes (`B005`), unchained `ImportError` re-raise (`B904`), and unbound loop lambdas (`B023`).
- Added unit test `test_db_response_accepts_metadata` in `tests/test_engines_and_tools.py`.

### Production Hardening & Performance
- **Gunicorn + Non-Root Container (`Dockerfile`, `start_app.sh`):** Switched Docker entrypoint from Flask dev server to Gunicorn (`eventlet` worker), added non-root `appuser` (UID 1000) and container `HEALTHCHECK` against `/api/health`.
- **Docker Compose & Kubernetes (`docker-compose.yml`, `k8s/trendpulse-deployment.yaml`):** Added `healthcheck` definitions and `service_healthy` startup ordering, updated K8s image to `ghcr.io/pellenybe/trend-pulse:latest`, and added `livenessProbe`, `readinessProbe`, resource limits, and `runAsNonRoot`.
- **Security & Proxy Support (`app.py`, `.env.example`, `templates/index.html`):**
  - Masked all sensitive config keys (`*KEY*`, `*SECRET*`, `*PASSWORD*`, `*TOKEN*`) in `GET /api/config` and protected them from being overwritten by masked placeholders in `POST /api/config`.
  - Added `ProxyFix` (`TRUST_PROXY_COUNT`) for accurate client IPs behind reverse proxies, documented `CORS_ALLOWED_ORIGINS` in `.env.example`, and made engine iframe URLs protocol-aware (`https:`/`http:`) to avoid Mixed Content errors.
- **Caching, Shutdown & Indicators (`app.py`, `MindSpider/main.py`):**
  - Bounded `API_CACHE` (max 256 entries), included `request.args` in cache keys, prevented caching HTTP `>= 400` error responses, and added stale-IP eviction to `check_rate_limit`.
  - Added `SIGTERM` graceful shutdown handling and guarded shutdown logging when `stderr` is closed.
  - Replaced `pandas-ta` in `MindSpider/main.py` with native `pandas`/`numpy` calculations (eliminating `numba`/`llvmlite` overhead and `Pandas4Warning` deprecations).
- **Assets & CI (`static/image/`, `.github/workflows/ci.yml`):** Compressed landing-page PNGs from ~17.4 MB to ~529 KB (-97%), replaced bare `except:` blocks, and added `ruff` + `pip-audit` checks to CI.

### Security & Dependencies
- Upgraded Docker and CI runtime to Python `3.13` (`Dockerfile`, `.github/workflows/ci.yml`), migrated Gunicorn from deprecated/removed `eventlet` (dropped in Gunicorn 27 and incompatible with Python 3.13) to `gthread` + `simple-websocket>=1.1.0` (`Dockerfile`, `start_app.sh`, `requirements.txt`), and bumped minimum dependency floors across `requirements.txt`, `MindSpider/requirements.txt`, and `requirements_ml.txt` (`cryptography>=51.0.1`, `openai>=3.69.1`, `SQLAlchemy>=2.1.10`, `python-socketio>=5.20.0`, `python-engineio>=4.15.3`, `pydantic-settings>=2.16.4`, `PyYAML>=6.0.5`, `soupsieve>=4.1.5`, `lxml>=6.2.1`, `playwright>=1.66.0`, `redis>=8.2.1`, `qdrant-client>=1.20.1`, `scikit-learn>=1.10.0`, `filelock>=4.6.1`, `idna>=3.22`, `urllib3>=2.8.1`, `tqdm>=4.70.2`, `transformers>=5.27.1`), resolving Dependabot PRs `#42`–`#52`.
- Synced and upgraded Python & GitHub Actions dependencies across `requirements.txt`, `requirements_ml.txt`, `MindSpider/requirements.txt`, `.github/workflows/ci.yml`, and `.github/workflows/docker_ci.yml` (`numpy>=2.5.5`, `pandas>=3.1.2`, `openai>=3.62.0`, `streamlit>=1.68.0`, `soupsieve>=4.1.4`, `json-repair>=0.64.10`, `PyYAML>=6.0.4`, `tqdm>=4.70.1`, `httpx>=0.29.0`, `tenacity>=9.2.1`, `actions/setup-node@v6`, `docker/login-action@v4`).
- Upgraded all core, ML, and MindSpider dependencies across `requirements.txt`, `requirements_ml.txt`, and `MindSpider/requirements.txt` to their newest compatible versions (Python 3.12+), resolving open Dependabot security alerts (`anyio`, `certifi`, `cryptography`, `filelock`, `fsspec`, `h2`, `hpack`, `idna`, `mem0ai`, `oauthlib`, `Pillow`, `pydantic-settings`, `Pygments`, `pymysql`, `aiomysql`, `python-dotenv`, `python-engineio`, `python-socketio`, `requests`, `sentence-transformers`, `setuptools`, `soupsieve`, `torch`, `transformers`, `urllib3`, `Werkzeug`).
- Migrated `ForumEngine` Mem0 vector storage (`ForumEngine/llm_host.py`) from `chromadb` (unpatched CVEs) to local on-disk `qdrant-client` (`./mem0_data`).
- Removed unused `asyncmy` dependency (unpatched CVE) from `MindSpider/requirements.txt`.

### Changed
- Aligned `Dockerfile` and `.github/workflows/ci.yml` to Python `3.12`.
- Modernized `MindSpider/config.py.example` to Pydantic v2 `SettingsConfigDict`.
- Removed deprecated `st.experimental_get_query_params()` fallbacks in `SingleEngineApp/` for Streamlit 1.67+ compatibility.
- Configured `asyncio_default_fixture_loop_scope = function` in `pytest.ini` for `pytest-asyncio` 1.5+.

## [1.0.0] - 2026-11-27

### Added
- **Unified Flask Command Center (`app.py`):** Central orchestrator with WebSocket streaming, engine lifecycle management, runtime configuration UI, and interactive market analytics dashboards (`/geo`, `/heat`, `/mem0`, `/oracle`, `/nexus`, `/omnifeed`, `/swarm`, `/ta_matrix`, `/portfolio_optimizer`, `/anomaly_radar`, `/news_feed`, `/stress_matrix`).
- **Multi-Agent Research Engines:**
  - `InsightEngine`: Financial database analytics, technical indicators (`pandas-ta`), portfolio optimization & backtesting, and financial sentiment analysis.
  - `QueryEngine`: Iterative web and news intelligence via Tavily.
  - `MediaEngine`: Multimodal web and media intelligence via Bocha / Anspire.
  - `ForumEngine`: Event-driven inter-agent debate moderation using Redis Pub/Sub and `Mem0` contextual memory.
  - `ReportEngine`: Structured IR validation, chart/table validation & repair, and HTML/Markdown/PDF report rendering.
  - `MindSpider`: OHLCV market data ingestion (`yfinance`), daily market topic extraction, sentiment scoring, and SQLAlchemy persistence (`SQLite`, `PostgreSQL`, `MySQL`).
- **Deployment & CI/CD:** Docker (`Dockerfile`, `docker-compose.yml`), Kubernetes manifests (`k8s/`), GitHub Actions CI, Docker GHCR publishing, and automated GitHub Release workflow.
- **Open-Source Governance:** Standardized MIT License (`LICENSE`), `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `CITATION.cff`, and GitHub Sponsors / Buy Me a Coffee funding configuration.
