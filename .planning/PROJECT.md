# AlgoTrader

## What This Is

An autonomous algorithmic trading platform that uses a quantitative mix of technical, fundamental, and sentiment signals to trade US stocks and ETFs through Alpaca. It backtests strategies against historical data, paper trades to validate, and provides a web dashboard for monitoring performance — all aimed at outperforming the S&P 500 index.

## Core Value

The system autonomously generates risk-adjusted returns that beat the S&P 500, validated through backtesting and paper trading before any real capital is deployed.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Backtest quantitative strategies against historical market data
- [ ] Autonomously execute trades on stocks and ETFs via Alpaca API
- [ ] Combine technical, fundamental, and sentiment signals for trade decisions
- [ ] Adapt trading frequency based on market conditions
- [ ] Enforce max 20% portfolio drawdown with automatic circuit breakers
- [ ] Paper trade through Alpaca before deploying real capital
- [ ] Display positions, P&L, trades, and strategy performance on a web dashboard
- [ ] Track and compare performance metrics (returns, Sharpe ratio, etc.) against S&P 500 benchmark

### Out of Scope

- Options trading — adds significant complexity, stocks + ETFs first
- Intraday high-frequency trading — infrastructure cost too high for personal use
- Mobile app — web dashboard accessible from phone browser
- Multi-broker support — Alpaca only for v1
- Real money trading — paper trading only until strategies are proven

## Context

The user is currently invested in index funds and believes algorithmic strategies can outperform passive index investing. This is a personal tool — one user, one portfolio. Alpaca was chosen because it offers free paper trading with API access and commission-free live trading for the eventual transition. The system needs to prove itself through backtesting and paper trading before any real capital discussion.

Quantitative strategy approach: combine multiple signal types (moving averages, breakouts, P/E ratios, earnings data, market sentiment) and use ML/statistical methods to weight them. The system decides when and how frequently to trade rather than following a fixed schedule.

**Critical emphasis from user:** Stock markets are mostly driven by news sentiments, quarterly earnings, and new deals between companies. News analysis is a first-class signal — not an afterthought. The system must actively analyze news when picking stocks, tracking earnings events, M&A activity, and sentiment shifts as primary drivers alongside technical and fundamental signals.

## Constraints

- **Broker**: Alpaca API — paper trading environment first, live trading later
- **Data**: Alpaca's built-in market data as primary source, supplement with free APIs as needed
- **Risk**: Max 20% portfolio drawdown — hard stop, system halts trading if breached
- **Latency**: Not high-frequency — seconds/minutes acceptable, not microseconds
- **Cost**: Minimize ongoing costs — free data sources preferred, paid only if essential

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Alpaca as broker/data provider | Free paper trading, clean API, commission-free live trading | -- Pending |
| Paper trading before real capital | Must prove strategy works before risking money | -- Pending |
| Quantitative multi-signal approach | Single-signal strategies unlikely to consistently beat S&P | -- Pending |
| Adaptive trade frequency | Market conditions vary — fixed frequency leaves money on the table | -- Pending |
| Web dashboard for monitoring | Need visual performance tracking and system health monitoring | -- Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? -> Move to Out of Scope with reason
2. Requirements validated? -> Move to Validated with phase reference
3. New requirements emerged? -> Add to Active
4. Decisions to log? -> Add to Key Decisions
5. "What This Is" still accurate? -> Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-15 after initialization*
