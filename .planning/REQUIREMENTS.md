# Requirements: AlgoTrader

**Defined:** 2026-04-15
**Core Value:** The system autonomously generates risk-adjusted returns that beat the S&P 500, validated through backtesting and paper trading before any real capital is deployed.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Data Infrastructure

- [ ] **DATA-01**: User can ingest historical OHLCV data with point-in-time enforcement (no future data leakage)
- [ ] **DATA-02**: User can access corporate-action-adjusted prices (splits, dividends) for accurate backtesting

### Backtesting

- [ ] **BACK-01**: User can backtest strategies using an event-driven engine where identical code runs in backtest and live modes
- [ ] **BACK-02**: User can view performance reports (Sharpe ratio, max drawdown, CAGR) compared against S&P 500 benchmark

### Technical Signals

- [ ] **TECH-01**: User can generate standard technical indicators (SMA, EMA, RSI, MACD, Bollinger Bands) on any symbol
- [ ] **TECH-02**: User can run a baseline strategy module that combines technical signals for trade decisions
- [ ] **TECH-03**: User can compare strategy returns against S&P 500 index performance over the same period

### News Sentiment

- [ ] **NEWS-01**: System subscribes to Alpaca's real-time news WebSocket and ingests headlines for tracked symbols
- [ ] **NEWS-02**: System classifies news events by type (earnings announcement, M&A activity, general market news)

### Risk Management

- [ ] **RISK-01**: System enforces a 20% max drawdown hard stop that halts all trading, with a 12% soft warning threshold
- [ ] **RISK-02**: System limits position sizing to 1-3% of portfolio per individual position

### Execution

- [ ] **EXEC-01**: System executes trades autonomously through Alpaca's paper trading API
- [ ] **EXEC-02**: System tracks order lifecycle through states (submitted, partial, filled, cancelled, rejected)
- [ ] **EXEC-03**: System reconciles positions between internal state and Alpaca's reported positions
- [ ] **EXEC-04**: System alerts on feed failures, order rejections, and connectivity issues

### Dashboard

- [ ] **DASH-01**: User can view current positions and unrealized/realized P&L on a web dashboard
- [ ] **DASH-02**: User can view trade history with the signal scores that drove each decision
- [ ] **DASH-03**: User can view performance metrics (Sharpe ratio, drawdown, returns) compared against S&P 500
- [ ] **DASH-04**: User can view system health status including circuit breaker state, feed health, and uptime

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Data Infrastructure

- **DATA-03**: Survivorship-bias-free universe management (historical S&P 500 constituent tracking)

### Backtesting

- **BACK-03**: Slippage and transaction cost modeling (0.05-0.10% per trade)
- **BACK-04**: Walk-forward rolling out-of-sample validation
- **BACK-05**: Hold-out test set enforcement (last 2 years untouched)

### News Sentiment

- **NEWS-03**: FinBERT financial sentiment scoring on news headlines
- **NEWS-04**: Post-Earnings Announcement Drift (PEAD) trading signal
- **NEWS-05**: M&A activity monitoring via SEC EDGAR filings

### Risk Management

- **RISK-03**: Portfolio-level correlation checks before opening positions (sector concentration limits)
- **RISK-04**: Persistent circuit breaker state that survives process restarts

### Advanced Signals

- **ADV-01**: Multi-signal ML ensemble weighting (XGBoost/RF meta-model)
- **ADV-02**: Market regime detection (VIX-based) for adaptive signal weights
- **ADV-03**: Strategy performance decay detection (rolling Sharpe monitoring)

### Dashboard

- **DASH-05**: TradingView Lightweight Charts for interactive OHLCV display
- **DASH-06**: Real-time WebSocket updates for live position/P&L changes

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Options trading | Significant complexity increase; stocks + ETFs sufficient for v1 thesis |
| High-frequency intraday trading | Infrastructure cost too high for personal use; microsecond latency not feasible |
| Mobile app | Web dashboard accessible from phone browser |
| Multi-broker support | Alpaca only for v1; no need to abstract broker layer yet |
| Real money trading | Paper trading only until strategies are proven with consistent alpha |
| Social media sentiment | High noise-to-signal ratio; validate financial news NLP first |
| Auto-strategy discovery | Generates spurious patterns; manual strategy design with automated validation |
| Live trading execution | Deferred until paper trading demonstrates consistent positive alpha |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| DATA-01 | Phase 1 | Pending |
| DATA-02 | Phase 1 | Pending |
| BACK-01 | Phase 1 | Pending |
| BACK-02 | Phase 1 | Pending |
| TECH-01 | Phase 1 | Pending |
| TECH-02 | Phase 1 | Pending |
| TECH-03 | Phase 1 | Pending |
| NEWS-01 | Phase 2 | Pending |
| NEWS-02 | Phase 2 | Pending |
| RISK-01 | Phase 2 | Pending |
| RISK-02 | Phase 2 | Pending |
| EXEC-01 | Phase 3 | Pending |
| EXEC-02 | Phase 3 | Pending |
| EXEC-03 | Phase 3 | Pending |
| EXEC-04 | Phase 3 | Pending |
| DASH-01 | Phase 4 | Pending |
| DASH-02 | Phase 4 | Pending |
| DASH-03 | Phase 4 | Pending |
| DASH-04 | Phase 4 | Pending |

**Coverage:**
- v1 requirements: 18 total
- Mapped to phases: 18
- Unmapped: 0

---
*Requirements defined: 2026-04-15*
*Last updated: 2026-04-15 after roadmap creation*
