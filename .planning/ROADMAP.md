# Roadmap: AlgoTrader

## Overview

AlgoTrader is built in four phases that match natural delivery boundaries: first prove strategies work offline (data + backtesting + technical signals), then layer in live signal inputs with risk controls, then wire up autonomous paper trading execution, and finally expose everything through a monitoring dashboard. Each phase delivers a coherent, independently verifiable capability before the next begins.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Backtesting Foundation** - Data pipeline, event-driven backtest engine, technical signals, and benchmark reporting
- [ ] **Phase 2: Signal Engine & Risk Controls** - News sentiment ingestion/classification and portfolio risk guardrails
- [ ] **Phase 3: Live Paper Trading Execution** - Autonomous trade execution via Alpaca paper trading with full order lifecycle management
- [ ] **Phase 4: Monitoring Dashboard** - Web dashboard for positions, P&L, trade history, performance metrics, and system health

## Phase Details

### Phase 1: Backtesting Foundation
**Goal**: Users can backtest quantitative strategies against historical market data and see performance reports compared to S&P 500
**Depends on**: Nothing (first phase)
**Requirements**: DATA-01, DATA-02, BACK-01, BACK-02, TECH-01, TECH-02, TECH-03
**Success Criteria** (what must be TRUE):
  1. User can run a backtest on any stock/ETF symbol using historical OHLCV data with no future data leakage
  2. User can see a performance report showing Sharpe ratio, max drawdown, and CAGR benchmarked against S&P 500
  3. User can generate technical indicators (SMA, EMA, RSI, MACD, Bollinger Bands) on any symbol and use them in a strategy
  4. The same strategy code runs identically in backtest mode and live mode (no separate implementations)
  5. Corporate-action-adjusted prices are used automatically, preventing split/dividend distortion in results
**Plans**: TBD

### Phase 2: Signal Engine & Risk Controls
**Goal**: The system ingests live news, classifies events, and enforces portfolio-level risk limits before any trade is placed
**Depends on**: Phase 1
**Requirements**: NEWS-01, NEWS-02, RISK-01, RISK-02
**Success Criteria** (what must be TRUE):
  1. System receives real-time news headlines for tracked symbols via Alpaca WebSocket without polling
  2. System classifies each news event into a category (earnings announcement, M&A activity, general market news) automatically
  3. System halts all trading activity when portfolio drawdown reaches 20%, with a soft warning triggered at 12%
  4. No single position exceeds 3% of portfolio value at time of order submission
**Plans**: TBD

### Phase 3: Live Paper Trading Execution
**Goal**: The system autonomously executes trades through Alpaca paper trading and maintains accurate internal state throughout the order lifecycle
**Depends on**: Phase 2
**Requirements**: EXEC-01, EXEC-02, EXEC-03, EXEC-04
**Success Criteria** (what must be TRUE):
  1. System places buy and sell orders autonomously via Alpaca paper trading API based on strategy signals
  2. System tracks each order through all states (submitted, partial, filled, cancelled, rejected) and reflects current state accurately
  3. Internal position state matches Alpaca-reported positions after every fill and at session start
  4. System emits an alert when a news feed fails, an order is rejected, or connectivity to Alpaca is lost
**Plans**: TBD

### Phase 4: Monitoring Dashboard
**Goal**: User can monitor all system activity — positions, trade history, performance vs benchmark, and system health — from a single web interface
**Depends on**: Phase 3
**Requirements**: DASH-01, DASH-02, DASH-03, DASH-04
**Success Criteria** (what must be TRUE):
  1. User can view all current open positions with unrealized and realized P&L on a web dashboard
  2. User can view the full trade history with the signal scores (technical, news, risk) that drove each decision
  3. User can view Sharpe ratio, drawdown curve, and cumulative returns plotted against S&P 500 benchmark
  4. User can see system health status: circuit breaker state (active/inactive), feed health, and uptime
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Backtesting Foundation | 0/TBD | Not started | - |
| 2. Signal Engine & Risk Controls | 0/TBD | Not started | - |
| 3. Live Paper Trading Execution | 0/TBD | Not started | - |
| 4. Monitoring Dashboard | 0/TBD | Not started | - |
