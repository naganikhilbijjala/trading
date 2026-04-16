# Architecture Research

**Domain:** Autonomous Algorithmic Trading Platform
**Researched:** 2026-04-15
**Confidence:** HIGH

## Standard Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PRESENTATION LAYER                           │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Web Dashboard (React + WebSocket)                           │   │
│  │  Positions | P&L | Trades | Strategy Perf | System Health   │   │
│  └──────────────────────────┬───────────────────────────────────┘   │
└─────────────────────────────┼───────────────────────────────────────┘
                              │ REST + WebSocket
┌─────────────────────────────┼───────────────────────────────────────┐
│                        API LAYER                                    │
│  ┌──────────────────────────┴───────────────────────────────────┐   │
│  │  FastAPI Server  (REST endpoints + WebSocket relay)          │   │
│  └──────────────────────────┬───────────────────────────────────┘   │
└─────────────────────────────┼───────────────────────────────────────┘
                              │ Internal function calls / shared DB
┌─────────────────────────────┼───────────────────────────────────────┐
│                        TRADING ENGINE (Core)                        │
│                                                                     │
│  ┌──────────────┐    Events    ┌──────────────────────────────┐     │
│  │ Data Handler │─────────────▶│      Event Queue             │     │
│  │  (Market +   │              │  MARKET → SIGNAL → ORDER     │     │
│  │   News feed) │              │        → FILL                │     │
│  └──────────────┘              └──────────┬───────────────────┘     │
│                                           │                         │
│  ┌─────────────────────────────────────────┼─────────────────────┐  │
│  │                    Event Loop           │                     │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──┴───────────┐        │  │
│  │  │ Strategy     │  │  Portfolio   │  │  Execution   │        │  │
│  │  │ Engine       │  │  Manager     │  │  Handler     │        │  │
│  │  │ (Signals)    │  │  (Orders +   │  │  (Alpaca)    │        │  │
│  │  │              │  │   Risk)      │  │              │        │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘        │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐  │
│  │ Backtesting  │    │ Risk Manager │    │ Performance Tracker  │  │
│  │ Engine       │    │ (Circuit     │    │ (Sharpe, drawdown,   │  │
│  │              │    │  Breaker)    │    │  vs S&P benchmark)   │  │
│  └──────────────┘    └──────────────┘    └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────┼───────────────────────────────────────┐
│                        DATA LAYER                                   │
│  ┌──────────────┐  ┌────────────────┐  ┌──────────────────────┐    │
│  │ Time-Series  │  │ Relational DB  │  │  In-Memory State     │    │
│  │ (price bars, │  │ (positions,    │  │  (current portfolio, │    │
│  │  indicators) │  │  trades,orders)│  │   open orders)       │    │
│  └──────────────┘  └────────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────┼───────────────────────────────────────┐
│                        EXTERNAL INTEGRATIONS                        │
│  ┌──────────────┐  ┌────────────────┐  ┌──────────────────────┐    │
│  │ Alpaca       │  │ Alpaca News    │  │  Supplemental Data   │    │
│  │ Market Data  │  │ API (Benzinga  │  │  (earnings calendar, │    │
│  │ (REST + WS)  │  │  WebSocket)    │  │   free APIs)         │    │
│  └──────────────┘  └────────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Communicates With |
|-----------|----------------|-------------------|
| Data Handler | Ingests market bars and news streams, normalizes to standard format, emits MarketEvents | Event Queue, Database |
| Event Queue | Central in-memory queue routing MARKET → SIGNAL → ORDER → FILL events | All trading engine components |
| Strategy Engine | Consumes MarketEvents, runs multi-signal logic (technical + fundamental + sentiment), emits SignalEvents | Event Queue, Data Handler |
| Portfolio Manager | Converts SignalEvents to OrderEvents with position sizing; tracks open positions, unrealized P&L | Event Queue, Risk Manager, Database |
| Risk Manager | Enforces drawdown limits, position caps, circuit breakers; blocks orders that violate rules; halts system at 20% drawdown | Portfolio Manager, Execution Handler |
| Execution Handler | Sends OrderEvents to Alpaca (paper or live), receives fills, emits FillEvents | Event Queue, Alpaca API |
| Backtesting Engine | Replays historical data through the same Data Handler → Strategy → Portfolio → Execution pipeline | Data Handler, Database |
| Performance Tracker | Records trade outcomes, calculates Sharpe ratio, drawdown, win rate, compares vs S&P 500 | Database, Dashboard API |
| FastAPI Server | Exposes REST + WebSocket endpoints for the dashboard; relays live system state | Portfolio Manager, Performance Tracker, Dashboard |
| Web Dashboard | Displays positions, P&L, trade history, strategy performance, system health | FastAPI WebSocket |
| News Processor | Subscribes to Alpaca News WebSocket, extracts ticker symbols, classifies event type (earnings/M&A/sentiment), scores sentiment | Data Handler / Strategy Engine |

## Recommended Project Structure

```
trading/
├── core/                       # Trading engine (the system's heart)
│   ├── events.py               # Event types: MarketEvent, SignalEvent, OrderEvent, FillEvent
│   ├── event_loop.py           # Main loop: drives heartbeat, routes events
│   ├── data_handler.py         # Abstract base: historical and live data interface
│   ├── strategy.py             # Abstract base: consumes market data, emits signals
│   ├── portfolio.py            # Position tracking, order sizing, P&L calculation
│   ├── risk_manager.py         # Drawdown monitor, circuit breaker, position limits
│   └── execution_handler.py    # Abstract base: simulated and live broker interface
│
├── data/                       # Data ingestion and storage
│   ├── alpaca_market_data.py   # Alpaca REST + WebSocket market data client
│   ├── alpaca_news.py          # Alpaca News WebSocket subscriber + normalizer
│   ├── historical_loader.py    # Loads stored price data for backtesting
│   └── database.py             # SQLite/PostgreSQL schema and query layer
│
├── strategies/                 # Concrete strategy implementations
│   ├── base_strategy.py        # Base class with signal weighting utilities
│   ├── technical.py            # Moving averages, breakouts, momentum
│   ├── fundamental.py          # P/E ratios, earnings surprise, value signals
│   ├── sentiment.py            # News sentiment scoring (FinBERT or LLM-based)
│   └── combined.py             # Multi-signal combiner with adaptive weighting
│
├── news/                       # News analysis pipeline (first-class component)
│   ├── event_classifier.py     # Tags news: EARNINGS | M&A | SENTIMENT | OTHER
│   ├── sentiment_scorer.py     # FinBERT or LLM scoring of headlines/content
│   ├── earnings_tracker.py     # Upcoming earnings calendar, beat/miss detection
│   └── signal_bridge.py        # Converts news events into strategy-ready signals
│
├── backtesting/                # Backtesting infrastructure
│   ├── backtest_engine.py      # Runs historical replay through the core engine
│   ├── performance.py          # Sharpe ratio, drawdown, CAGR, S&P comparison
│   └── report.py               # Generates backtest summary output
│
├── broker/                     # Broker integrations
│   ├── alpaca_paper.py         # Alpaca paper trading execution handler
│   └── alpaca_live.py          # Alpaca live trading execution handler (Phase 2+)
│
├── api/                        # FastAPI web server
│   ├── main.py                 # App init, CORS, WebSocket manager
│   ├── routes/
│   │   ├── positions.py        # GET /positions, GET /portfolio
│   │   ├── trades.py           # GET /trades, GET /orders
│   │   ├── performance.py      # GET /performance, GET /benchmark
│   │   └── system.py           # GET /health, POST /halt, POST /resume
│   └── ws/
│       └── live_feed.py        # WebSocket broadcaster for real-time updates
│
├── dashboard/                  # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── Positions.tsx
│   │   │   ├── PnLChart.tsx
│   │   │   ├── TradeHistory.tsx
│   │   │   ├── StrategyMetrics.tsx
│   │   │   └── SystemHealth.tsx
│   │   └── hooks/
│   │       └── useWebSocket.ts # WebSocket connection manager
│   └── public/
│
├── config/
│   ├── settings.py             # Centralised settings (env vars, trading params)
│   └── logging.py              # Structured logging setup
│
└── tests/
    ├── unit/                   # Per-component tests
    └── integration/            # Full pipeline tests with mock broker
```

### Structure Rationale

- **core/:** The event-driven engine is isolated from all external dependencies. The same code runs in backtest mode (with historical data) and live mode (with real feeds) because Data Handler and Execution Handler are abstract interfaces — the engine never knows which mode it's in.
- **strategies/:** Strategies are plugins. Adding a new signal type means adding a file here, not touching core engine logic. This enables safe iteration.
- **news/:** News analysis is separated from strategies because it has its own pipeline: subscribe → classify → score → bridge to signal. Merging it into strategy code creates tight coupling and makes it harder to test.
- **backtesting/:** Shares core engine components — no separate backtesting codebase. Same Portfolio, same Risk Manager, same Strategy logic. Only the Data Handler and Execution Handler swap to their historical/simulated implementations.
- **api/ and dashboard/:** Strictly read-only consumers of system state. They never write to the trading engine directly. The only write path is the halt/resume control endpoint, which goes through the Risk Manager.

## Architectural Patterns

### Pattern 1: Event-Driven Core Loop

**What:** All trading activity is expressed as events on a queue: MARKET → SIGNAL → ORDER → FILL. Each component subscribes to one event type and emits the next.

**When to use:** Always — this is the correct pattern for trading systems. It enables the same code path for both backtest and live trading, enforces temporal ordering (no look-ahead bias structurally), and makes the system auditable.

**Trade-offs:** Slightly more boilerplate than a direct function call chain, but the auditability and backtest/live code reuse pay for themselves immediately.

**Example:**
```python
# Main event loop — identical for backtest and live
while True:
    heartbeat()  # DataHandler drip-feeds next bar or live tick

    while not event_queue.empty():
        event = event_queue.get()

        if event.type == EventType.MARKET:
            strategy.on_market(event)      # emits SignalEvent
        elif event.type == EventType.SIGNAL:
            portfolio.on_signal(event)     # emits OrderEvent (after risk check)
        elif event.type == EventType.ORDER:
            execution.on_order(event)      # emits FillEvent
        elif event.type == EventType.FILL:
            portfolio.on_fill(event)       # updates position state
```

### Pattern 2: Abstract Data Handler Interface

**What:** DataHandler exposes a common interface regardless of data source. HistoricalDataHandler reads from SQLite. LiveDataHandler subscribes to Alpaca WebSocket. Strategy code calls `data_handler.get_latest_bars(symbol, N)` and never knows which one is active.

**When to use:** Always — this is the key that makes backtesting and live trading run identical strategy code.

**Trade-offs:** Requires discipline to keep the interface consistent when adding new data sources (e.g., news). Worth the constraint — this interface is the system's most important abstraction.

**Example:**
```python
class DataHandler(ABC):
    @abstractmethod
    def get_latest_bars(self, symbol: str, N: int) -> list[Bar]: ...

    @abstractmethod
    def get_latest_news(self, symbol: str) -> list[NewsEvent]: ...

    @abstractmethod
    def update_bars(self) -> None:  # called each heartbeat
        ...
```

### Pattern 3: News as First-Class Events

**What:** News events enter the system through the same event queue as price data, tagged as MARKET events with a subtype of NEWS. The strategy engine processes both price bars and news events in order, preserving the temporal causal chain.

**When to use:** Required here given the user's emphasis on news as a primary signal. Treating news as a post-hoc filter applied after a technical signal is generated misses the point — news is a primary trigger.

**Trade-offs:** Requires the news pipeline (classifier + sentiment scorer) to be fast enough to not stall the event loop. Use async processing or a pre-scored news queue to keep latency acceptable.

**Example:**
```python
@dataclass
class NewsEvent:
    type: EventType = EventType.MARKET
    subtype: str = "NEWS"
    symbol: str
    headline: str
    sentiment_score: float        # -1.0 to 1.0
    event_class: str              # EARNINGS | M&A | GENERAL
    timestamp: datetime

# Strategy receives both price bars and news events
def on_market(self, event: MarketEvent | NewsEvent):
    if isinstance(event, NewsEvent):
        self._update_sentiment_state(event)
    else:
        self._evaluate_combined_signal()
```

### Pattern 4: Layered Risk Checks

**What:** Risk management operates at two levels — per-strategy and portfolio-global. Strategy-level checks enforce position sizing rules. Portfolio-level (global) risk manager holds the circuit breaker that halts the entire system at the 20% drawdown threshold.

**When to use:** Always for a system with a hard stop requirement.

**Trade-offs:** Global risk manager becomes a dependency for the Portfolio Manager. Keep it stateless except for tracking peak portfolio value and current drawdown.

## Data Flow

### Market Data Flow (Live Trading)

```
Alpaca Market Data WebSocket
    ↓ (raw OHLCV bar)
DataHandler.update_bars()
    ↓ (normalise, store to DB)
MarketEvent → Event Queue
    ↓
Strategy Engine.on_market()
    ↓ (compute technical + fundamental + sentiment signals)
SignalEvent (symbol, direction, strength) → Event Queue
    ↓
Portfolio Manager.on_signal()
    ↓ (size position, check risk rules)
Risk Manager.check_order()
    ↓ (pass or block)
OrderEvent → Event Queue
    ↓
Execution Handler.on_order()
    ↓ (send to Alpaca paper/live API)
FillEvent (actual price, qty, commission) → Event Queue
    ↓
Portfolio Manager.on_fill()
    ↓ (update positions, record to DB)
Performance Tracker.record_trade()
    ↓
FastAPI WebSocket broadcast
    ↓
Dashboard update
```

### News Data Flow

```
Alpaca News WebSocket (Benzinga feed)
    ↓ (headline, symbols, content)
News Processor.on_raw_news()
    ↓ (classify event type: EARNINGS | M&A | GENERAL)
Event Classifier
    ↓ (score sentiment: FinBERT or LLM)
Sentiment Scorer
    ↓ (enrich with earnings calendar context if EARNINGS)
Earnings Tracker
    ↓
NewsEvent (symbol, score, event_class) → Event Queue
    ↓
Strategy Engine.on_market(NewsEvent)
    ↓ (update symbol-level sentiment state, may trigger signal)
[continues through normal flow above]
```

### Backtest Data Flow

```
Historical DB (price bars for date range)
    ↓
HistoricalDataHandler.update_bars()   ← drip-feeds one bar at a time
    ↓ (same MarketEvent format as live)
[identical event loop to live trading]
    ↓
SimulatedExecutionHandler  ← fills at next bar open + slippage model
    ↓
Backtest Performance Report (Sharpe, CAGR, max drawdown, vs S&P 500)
```

### Dashboard Real-Time Feed

```
Portfolio Manager state change
    ↓ (position update, fill, P&L change)
FastAPI WebSocket Manager
    ↓ (broadcast to all connected clients)
React Dashboard
    ↓ (update only changed components)
User sees live positions, P&L, alerts
```

## Suggested Build Order

The components have strict dependencies. This order respects them:

| Phase | Components | Why This Order |
|-------|------------|----------------|
| 1 — Data Foundation | DataHandler interface, Alpaca market data client, historical data loader, SQLite schema | Everything depends on data. No strategy, no backtesting, no live trading without clean data. |
| 2 — Backtesting Core | Events, Event Queue, Event Loop, simulated execution handler, portfolio manager (stateless), basic performance metrics | Backtest validates strategy logic before touching live markets. Build the loop before the strategies that run in it. |
| 3 — Technical Strategy | Technical signal module (MAs, breakouts, momentum), backtesting integration, initial S&P benchmark comparison | Establish a working baseline strategy to validate the pipeline end-to-end. |
| 4 — Risk Manager | Drawdown monitor, circuit breaker, position sizing rules, global halt mechanism | Risk controls must be in place before connecting to any live or paper account. |
| 5 — News Pipeline | Alpaca News subscriber, event classifier, sentiment scorer, signal bridge | News is a first-class signal but complex. Build after the core pipeline is proven so you can measure its incremental contribution. |
| 6 — Fundamental Signals | P/E data ingestion, earnings calendar, fundamental scoring, signal combiner | Adds to strategy depth after news pipeline is validated. |
| 7 — Alpaca Paper Trading | Live DataHandler (WebSocket), Alpaca execution handler (paper), live portfolio manager | Transition to paper trading only after full backtest validation and risk controls confirmed working. |
| 8 — Dashboard + API | FastAPI server, WebSocket broadcaster, React dashboard components | Build last because it displays data that needs to exist. Dashboard components cannot be built before the data models they visualise. |

## Anti-Patterns

### Anti-Pattern 1: Separate Backtest and Live Codebases

**What people do:** Write backtesting code as a standalone script with vectorized numpy/pandas operations, then write separate live trading code that calls the broker API.

**Why it's wrong:** Strategies that perform well in the vectorized backtest fail in live trading because execution model mismatches (fill assumptions, slippage, timing) were never tested. Any strategy change must be made twice, and drift between the two codebases is inevitable.

**Do this instead:** Use the abstract DataHandler / ExecutionHandler interfaces so that backtest and live trading run identical strategy code. Only the concrete data source and execution handler swap out.

### Anti-Pattern 2: Look-Ahead Bias via Vectorized Signal Generation

**What people do:** Apply a rolling average across an entire pandas DataFrame in one operation, then use that column to generate signals.

**Why it's wrong:** Pandas vectorized operations have access to the entire time range simultaneously. At simulated time T, the strategy can "see" data from T+1 onwards even without explicit forward-referencing. Backtests become catastrophically optimistic.

**Do this instead:** Use the event-driven drip-feed pattern. The DataHandler exposes only bars up to the current simulated time. `get_latest_bars(symbol, N)` returns at most N bars ending at the current heartbeat — future data is structurally unavailable.

### Anti-Pattern 3: Risk Manager as an Afterthought

**What people do:** Build the trading engine, validate strategies, then add stop-loss and drawdown logic as simple checks in the execution handler.

**Why it's wrong:** The execution handler is too late in the pipeline — by then an order is already sized and ready to send. Risk controls need to intercept at the order-creation stage in the Portfolio Manager, and the global drawdown circuit breaker needs to halt the entire event loop, not just reject one order.

**Do this instead:** Risk Manager is a dependency of Portfolio Manager from Phase 1 of build. Every OrderEvent is validated by the Risk Manager before being placed on the queue.

### Anti-Pattern 4: News as a Filter on Technical Signals

**What people do:** Generate a technical trade signal, then check recent news to decide whether to execute it.

**Why it's wrong:** This misses the primary value of news: news events (earnings beats, M&A announcements) create directional opportunities before technical signals form. Treating news as a gating filter means entering positions late.

**Do this instead:** News signals enter the event queue independently and can trigger positions on their own, weighted against technical and fundamental confirmation. The signal combiner scores all three dimensions at each decision point rather than one gating another.

### Anti-Pattern 5: Dashboard Writing Directly to Trading Engine

**What people do:** Add "execute now" or "close position" buttons to the dashboard that call the Execution Handler directly.

**Why it's wrong:** Bypasses the Risk Manager entirely. A stale WebSocket message or UI race condition can send an order that would have been blocked.

**Do this instead:** Dashboard communicates only with the API layer. The API exposes only `POST /system/halt` and `POST /system/resume` controls, which go through the Risk Manager.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Alpaca Market Data (REST) | HTTP polling for historical bars; on-demand for fundamental snapshots | Rate limited — batch requests, cache aggressively |
| Alpaca Market Data (WebSocket) | Persistent subscription for live price bars | Use `alpaca-py` async data stream client; reconnect-on-drop logic required |
| Alpaca Trading API | REST for order submission; WebSocket for order updates | Use paper trading base URL until live deployment |
| Alpaca News API (WebSocket) | Persistent subscription at `wss://stream.data.alpaca.markets/v1beta1/news` | Subscribe to `["*"]` for all tickers; filter by symbol in processor |
| Earnings Calendar | Supplemental free API (e.g., Alpha Vantage earnings endpoint or SEC EDGAR) | Pre-fetch upcoming earnings for watchlist symbols nightly |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Strategy Engine ↔ Data Handler | Direct method call: `data_handler.get_latest_bars()` | DataHandler is an injected dependency — swappable for backtest vs live |
| Strategy Engine ↔ News Processor | NewsEvents on shared Event Queue | Decoupled; news processor is independently paced |
| Portfolio Manager ↔ Risk Manager | Synchronous function call before any order is placed | Risk Manager must be synchronous — an async check here creates race conditions |
| Trading Engine ↔ FastAPI Server | Shared database reads + optional in-memory state publication | Engine writes to DB; API reads from DB for REST endpoints; for WebSocket, engine publishes to an async queue the API broadcasts from |
| FastAPI Server ↔ Dashboard | REST for historical data; WebSocket for live updates | Separate connection per concern to avoid head-of-line blocking |

## Scaling Considerations

This is a single-user personal trading system. Scaling concerns are operational rather than load-based.

| Concern | Current Scope (1 user) | If Expanded Later |
|---------|------------------------|-------------------|
| Database | SQLite sufficient for personal use; all queries are time-bounded | Migrate to PostgreSQL + TimescaleDB extension when concurrent access or multi-account needed |
| News Processing Latency | Single-threaded async is sufficient; FinBERT inference takes ~50ms/headline on CPU | Move sentiment scoring to a separate process with a queue if news volume causes event loop stalls |
| Historical Data Volume | 5+ years of daily/hourly bars for ~500 symbols fits in a few GB of SQLite | Partition by year or migrate to TimescaleDB when query performance degrades |
| Strategy Complexity | Single combined strategy with weighted signals | If testing multiple strategies simultaneously, add a strategy registry and per-strategy portfolio tracking |
| Dashboard Connections | Single concurrent user — no concern | Add connection pooling and server-sent events if multiple concurrent viewers needed |

## Sources

- QuantStart Event-Driven Backtesting Series: https://www.quantstart.com/articles/Event-Driven-Backtesting-with-Python-Part-I/
- Alpaca Real-Time News Streaming: https://docs.alpaca.markets/docs/streaming-real-time-news
- Alpaca Python SDK (alpaca-py): https://alpaca.markets/sdks/python/
- QuantInsti Automated Trading Systems: https://www.quantinsti.com/articles/automated-trading-system/
- DEV Community: Simple Architecture Patterns for Algo Trading: https://dev.to/jungle_sven/simple-yet-effective-architecture-patterns-for-algorithmic-trading-5745
- NautilusTrader (production reference implementation): https://nautilustrader.io/
- FinRL-X Modular Architecture Paper: https://arxiv.org/html/2603.21330v1
- Nautilus Web Interface (FastAPI + React reference): https://github.com/Black101081/Nautilus-Web-Interface
- Interactive Brokers: Vector vs Event-Based Backtesting: https://www.interactivebrokers.com/campus/ibkr-quant-news/a-practical-breakdown-of-vector-based-vs-event-based-backtesting/
- Proof Engineering Trading Platform: https://medium.com/prooftrading/proof-engineering-the-algorithmic-trading-platform-b9c2f195433d

---
*Architecture research for: Autonomous Algorithmic Trading Platform*
*Researched: 2026-04-15*
