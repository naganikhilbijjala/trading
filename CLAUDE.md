<!-- GSD:project-start source:PROJECT.md -->
## Project

**AlgoTrader**

An autonomous algorithmic trading platform that uses a quantitative mix of technical, fundamental, and sentiment signals to trade US stocks and ETFs through Alpaca. It backtests strategies against historical data, paper trades to validate, and provides a web dashboard for monitoring performance — all aimed at outperforming the S&P 500 index.

**Core Value:** The system autonomously generates risk-adjusted returns that beat the S&P 500, validated through backtesting and paper trading before any real capital is deployed.

### Constraints

- **Broker**: Alpaca API — paper trading environment first, live trading later
- **Data**: Alpaca's built-in market data as primary source, supplement with free APIs as needed
- **Risk**: Max 20% portfolio drawdown — hard stop, system halts trading if breached
- **Latency**: Not high-frequency — seconds/minutes acceptable, not microseconds
- **Cost**: Minimize ongoing costs — free data sources preferred, paid only if essential
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Recommended Stack
### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Python | 3.12 | Runtime | 3.12 is the sweet spot — 3.13+ lacks full ecosystem compatibility for ML/quant libs; 3.12 is the latest fully stable version with broad library support |
| alpaca-py | 0.43.2 | Broker integration — orders, market data, news streaming, paper/live trading | Official Alpaca SDK, replaces deprecated `alpaca-trade-api`; includes `TradingClient`, `StockDataStream`, `NewsDataStream`, `NewsClient` |
| vectorbt | 0.28.5 | Backtesting engine — strategy evaluation, parameter sweeps, portfolio simulation | Fully vectorized (NumPy/Numba), 10–100x faster than Backtrader for large parameter sweeps; pure Python, no C compiler required; produces Sharpe, drawdown, CAGR natively |
| FastAPI | 0.135.x | Backend API — serves dashboard, exposes portfolio state, WebSocket push | Standard async Python API framework; native WebSocket support for real-time position/P&L push to dashboard |
| Next.js | 15.x | Frontend dashboard | Full-stack React framework; server components reduce client bundle; pairs cleanly with FastAPI WebSocket backend |
| PostgreSQL + TimescaleDB | 16.x + 2.x | Persistent storage — OHLCV bars, trades, signals, metrics | TimescaleDB is a Postgres extension adding hypertables and continuous aggregates, giving 10–100x faster time-series queries with standard SQL; no separate time-series DB needed |
| Redis | 7.x | In-process signal bus — pub/sub between strategy engine and order executor, position cache | Sub-millisecond latency; Redis 7+ includes built-in time series and pub/sub; prevents tight coupling between signal generation and order placement |
### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| pandas | 2.x | OHLCV data manipulation, signal alignment, backtest input | Always — the lingua franca of quant data; vectorbt, alpaca-py, and quantstats all speak pandas |
| numpy | 1.26.x / 2.x | Numerical arrays for signal computation | Always — underlying engine for all quant math; pin to 1.26.x if ML dependencies require it |
| pandas-ta | 0.4.71b0 | 130+ technical indicators as pandas extension (SMA, EMA, MACD, RSI, Bollinger Bands, ATR) | Technical signal computation; pure Python, no C compiler unlike TA-Lib |
| transformers (HuggingFace) | 4.x | Load and run FinBERT for news sentiment inference | News sentiment pipeline; use `pipeline("sentiment-analysis", model="ProsusAI/finbert")` |
| torch | 2.x | PyTorch runtime for FinBERT inference | Required by transformers; use CPU-only build (`torch` without CUDA) unless GPU available |
| scikit-learn | 1.5.x | Signal weight learning — logistic regression, cross-validation, feature scaling | Signal ensemble: train a meta-model to weight technical + fundamental + sentiment scores against forward returns |
| quantstats | 0.0.81 | Backtest analytics — Sharpe, Sortino, Calmar, max drawdown, monthly return heatmaps, HTML tear sheets | Post-backtest analysis and reporting; also benchmarks against SPY |
| yfinance | 1.2.2 | Supplemental fundamental data — P/E ratios, earnings dates, balance sheet | Alpaca has no fundamental data API; yfinance fills this gap for free; flag as unofficial API (Yahoo ToS) |
| SQLAlchemy | 2.0.x | ORM for PostgreSQL — models for trades, signals, metrics | Async-capable with asyncpg driver; use 2.0 style (not 1.x legacy) |
| asyncpg | 0.29.x | Async PostgreSQL driver | Fastest Python PostgreSQL driver; required for SQLAlchemy async mode |
| Alembic | 1.13.x | Database migrations | Schema versioning for trade/signal models |
| APScheduler | 3.10.x | Cron and interval task scheduler for strategy execution loop | Lighter than Celery for single-process trading engine; no Redis queue needed for scheduling (Redis used only for pub/sub) |
| pydantic | 2.x | Data validation — trade signals, config, order parameters | Already a dependency of alpaca-py and FastAPI; use v2 for 5–50x faster validation |
| Tailwind CSS | 3.x | Dashboard styling | Pairs with Next.js; component libraries (shadcn/ui) built on it |
| TradingView Lightweight Charts | 4.x | Candlestick and line charts in the dashboard | Purpose-built for financial data; canvas-based so handles thousands of OHLCV bars without DOM thrashing; free open-source license |
### Development Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| uv | Python dependency management | Replaces pip + venv; 10–100x faster installs; resolves lockfiles deterministically |
| pytest + pytest-asyncio | Testing — strategy logic, order routing, signal computation | `pytest-asyncio` needed for testing async FastAPI routes and streaming handlers |
| Jupyter / JupyterLab | Strategy research and signal exploration | Keep separate from production code; use for iterative signal development only |
| Docker + Docker Compose | Local dev environment — Postgres/TimescaleDB + Redis | Ensures consistent DB versions; never install Postgres locally for dev |
| python-dotenv | Secrets management — API keys, DB connection strings | Load `.env` into environment; never hardcode keys |
## Installation
# Python runtime — use uv for environment management
# Core trading
# Data and indicators
# NLP / sentiment
# Portfolio analytics
# ML signal weighting
# Storage
# Scheduling
# Backend API
# Dev tools
# Frontend (in /frontend directory)
## Alternatives Considered
| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| vectorbt | NautilusTrader | NautilusTrader for production-grade institutional systems where backtest-to-live parity is critical; overkill for personal retail trading with seconds/minutes latency tolerance |
| vectorbt | Backtrader | Backtrader if you want event-driven granularity (simulating partial fills, slippage per-tick); vectorbt is faster for parameter sweeps which matter more for multi-signal strategy research |
| vectorbt | zipline-reloaded | Only if coming from Quantopian legacy code; no advantage for greenfield |
| pandas-ta | TA-Lib | TA-Lib if you need speed on massive datasets and can handle C compiler setup; pandas-ta is "good enough" for seconds/minutes frequency and has no C dependency |
| APScheduler | Celery | Celery only if scaling to multiple workers/machines; for a single-process personal trading bot APScheduler has zero overhead vs Celery's Redis queue + worker process architecture |
| PostgreSQL + TimescaleDB | InfluxDB | InfluxDB if you need pure time-series with no relational data; TimescaleDB wins for trading because you need JOINs (e.g., signals → orders → fills) |
| PostgreSQL + TimescaleDB | SQLite | SQLite only for development prototyping; no concurrent write support, no time-series acceleration |
| TradingView Lightweight Charts | Recharts | Recharts for simple non-financial charts (e.g., bar chart of monthly returns); Lightweight Charts for candlestick/OHLCV visualization |
| FastAPI + Next.js | Streamlit | Streamlit only if dashboard is for internal research — it's slow for real-time WebSocket push and cannot be productionized easily |
| yfinance | Alpha Vantage | Alpha Vantage for free fundamental data with a more stable API (yfinance is unofficial); limited to 25 calls/day on free tier |
## What NOT to Use
| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `alpaca-trade-api` (old SDK) | Deprecated by Alpaca; no new features; broken on Python 3.12+ | `alpaca-py` (official replacement) |
| Zipline (original) | Abandoned after Quantopian shutdown 2020; Python 3.6 era dependencies | `zipline-reloaded` if you need it, or vectorbt |
| pyfolio | Abandoned — Quantopian shut down, last meaningful commit 2020; dependency conflicts with modern pandas | `quantstats` (actively maintained, same tear sheet functionality) |
| Backtrader for pure backtesting | Slower than vectorbt for parameter sweeps; single-threaded; its live trading integration is a separate concern | vectorbt for backtesting; alpaca-py directly for live execution |
| NLTK / VADER for financial sentiment | VADER is trained on social media, not financial text; produces poor results on earnings reports and SEC filings | `transformers` + `ProsusAI/finbert` (trained on financial corpus) |
| Django | Too heavyweight for a trading API backend; admin/ORM/auth bloat you don't need | FastAPI — async-first, Pydantic-native, 2x throughput |
| InfluxDB | Requires learning a separate query language (Flux); TimescaleDB gives time-series performance with plain SQL | PostgreSQL + TimescaleDB |
| Celery + RabbitMQ | Unnecessary complexity for single-user personal trading system | APScheduler for scheduling; Redis pub/sub for signal routing |
| VectorBT PRO | Requires paid sponsorship/invite; open-source vectorbt (free, Apache 2.0 with Commons Clause) covers all needs for this project | vectorbt (open-source, `pip install vectorbt`) |
## Stack Patterns by Variant
- Use Docker Compose to spin up Postgres/TimescaleDB + Redis locally
- Run the trading engine (`python engine.py`) and FastAPI (`uvicorn`) as separate processes
- Next.js dev server (`npm run dev`) talks to FastAPI
- Set `APCA_API_BASE_URL=https://paper-api.alpaca.markets` in `.env`
- Same code path as live trading — Alpaca paper environment is identical API surface
- No other configuration changes required
- Containerize engine + FastAPI together; keep Next.js on Vercel or same container
- TimescaleDB can be hosted on Timescale Cloud (managed, free tier available) or self-hosted
- Use systemd or Docker restart policies for auto-recovery after crashes
- Batch FinBERT inference: accumulate news items, run inference in batches of 32 for GPU/CPU efficiency
- Cache sentiment scores in Redis with TTL matching news freshness (e.g., 1 hour)
- Do NOT run FinBERT inference inline in the WebSocket news handler — offload to a queue
## Version Compatibility
| Package | Compatible With | Notes |
|---------|-----------------|-------|
| alpaca-py 0.43.x | Python 3.8–3.14 | Tested on 3.12; requires pydantic v2 |
| vectorbt 0.28.x | Python 3.10+ | Requires numpy; pin numpy <2.0 if issues arise |
| pandas-ta 0.4.71b0 | pandas 2.x | Pre-release but active; 0.3.x is stable alternative |
| transformers 4.x | torch 2.x, Python 3.10+ | Use `transformers[torch]` for auto-installing torch; CPU inference is fast enough for news sentiment at non-HFT frequencies |
| FastAPI 0.135.x | Pydantic v2, Python 3.9+ | Do NOT use pydantic v1 with FastAPI 0.100+ |
| SQLAlchemy 2.0.x | asyncpg 0.29.x | Must use `create_async_engine` with `postgresql+asyncpg://` DSN |
| TimescaleDB 2.x | PostgreSQL 16 | Use the `timescale/timescaledb:latest-pg16` Docker image |
## Architecture Note
## Sources
- [alpaca-py PyPI](https://pypi.org/project/alpaca-py/) — version 0.43.2 confirmed; HIGH confidence
- [Alpaca Historical News Data Docs](https://docs.alpaca.markets/docs/historical-news-data) — NewsClient and WebSocket streaming confirmed; HIGH confidence
- [Alpaca Sentiment Analysis Guide](https://alpaca.markets/learn/sentiment-analysis-with-news-api-and-transformers) — transformers library recommended by Alpaca; HIGH confidence
- [ProsusAI/finbert on HuggingFace](https://huggingface.co/ProsusAI/finbert) — FinBERT model availability confirmed; HIGH confidence
- [vectorbt PyPI](https://pypi.org/project/vectorbt/) — version 0.28.5, March 2026; HIGH confidence
- [NautilusTrader PyPI](https://pypi.org/project/nautilus_trader/) — version 1.225.0, April 2026; HIGH confidence
- [quantstats PyPI](https://pypi.org/project/quantstats/) — version 0.0.81, January 2026; HIGH confidence
- [pandas-ta PyPI](https://pypi.org/project/pandas-ta/) — version 0.4.71b0, September 2025; MEDIUM confidence (pre-release)
- [FastAPI PyPI](https://pypi.org/project/fastapi/) — version 0.135.x confirmed; HIGH confidence
- [autotradelab.com backtesting framework comparison](https://autotradelab.com/blog/backtrader-vs-nautilusttrader-vs-vectorbt-vs-zipline-reloaded) — Backtrader for retail live, vectorbt for research; MEDIUM confidence (single source)
- [TimescaleDB for Algorithmic Trading](https://siddharthqs.com/introduction-to-timescaledb-for-algorithmic-trading) — TimescaleDB trading use case; MEDIUM confidence
- [Redis real-time stock watchlist tutorial](https://redis.io/tutorials/build-a-real-time-stock-watchlist-with-redis/) — Redis pub/sub pattern for trading; HIGH confidence (official Redis docs)
- [TradingView Lightweight Charts GitHub](https://github.com/tradingview/lightweight-charts) — open-source financial chart library; HIGH confidence
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, or `.github/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
