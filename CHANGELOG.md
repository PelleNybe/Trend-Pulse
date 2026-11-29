# Changelog

All notable changes to **Trend Pulse** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security & Dependencies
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
