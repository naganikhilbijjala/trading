# Pitfalls Research

**Domain:** Autonomous algorithmic trading platform (stocks + ETFs, multi-signal, news sentiment, Alpaca)
**Researched:** 2026-04-15
**Confidence:** HIGH (backtesting biases, risk management) / MEDIUM (news sentiment specifics, strategy decay timelines)

---

## Critical Pitfalls

### Pitfall 1: Lookahead Bias in Backtesting

**What goes wrong:**
The strategy uses data that would not have been available at the decision time. Examples: using adjusted close prices to generate signals (adjustments are applied retroactively), loading news sentiment scores calculated on the full day's news feed before market open, accessing earnings data before the announcement date, or using technical indicators calculated with the final close before triggering an intraday signal.

**Why it happens:**
Data pipelines are typically loaded as complete datasets. The developer tests with all columns available simultaneously, not realizing that column B represents data that wasn't known when column A's signal fired. News data providers often timestamp article sentiment to the article publish time, but the actual price impact is measured retroactively.

**How to avoid:**
- Use point-in-time data — every data record must carry the timestamp at which it became available, not when it was describing.
- For earnings: use the announcement datetime, not the period end date.
- For technical indicators: calculate rolling windows strictly on data available at `t-1`, never including bar `t` when generating a signal for bar `t`.
- For news: ensure the sentiment score timestamp is the article ingest time, and confirm no future articles are included in the sentiment window.
- Design a `DataUniverse` class that enforces temporal boundaries — queries against it should throw errors if you ask for data ahead of simulation time.

**Warning signs:**
- Backtest Sharpe ratio above 2.5 on daily bars — extraordinary results almost always indicate data leakage.
- Strategy performs significantly better in backtests than forward paper tests on the same historical period.
- Signals fire at open using "close" prices of the same bar.

**Phase to address:**
Backtesting infrastructure phase (first phase that touches historical data). Enforce this at the data layer before any strategy code is written.

---

### Pitfall 2: Overfitting / Curve Fitting the Historical Data

**What goes wrong:**
Strategy parameters are tuned to fit the specific noise patterns of the historical dataset, not genuine market behavior. The backtest shows exceptional returns but live performance immediately deteriorates. This includes "implicit fitting" — choosing strategy structure based on which approach looked best on historical charts before formalizing the rules.

**Why it happens:**
With enough parameters and iterations, any model will find patterns that explain past data. Multi-signal strategies are especially vulnerable because combining signals multiplicatively creates enormous parameter space. Data snooping bias — trying many combinations and reporting the best — invalidates statistical significance.

**How to avoid:**
- Hold out a strict, never-touched test set (minimum last 2 years of data) before any strategy development begins. This is the final evaluation only.
- Use walk-forward optimization: train on rolling N-month window, validate on next M-month window, repeat forward through history.
- Prefer fewer parameters. A strategy with 3 parameters and 100 trades is more robust than one with 10 parameters and 100 trades.
- Apply the deflated Sharpe ratio correction — adjust expected Sharpe downward based on number of trials tested.
- Run Monte Carlo simulations to verify the edge is not explainable by random chance.
- Rule of thumb: require minimum 30 trades per parameter in the in-sample window.

**Warning signs:**
- Strategy parameters end up at non-round numbers (e.g., RSI(17) instead of RSI(14)) without fundamental justification.
- Walk-forward efficiency below 50% (out-of-sample underperforms in-sample by more than half).
- Strategy only performs well in one specific historical sub-period.

**Phase to address:**
Backtesting framework phase. Bake walk-forward validation and hold-out set enforcement into the backtesting engine itself, not as an afterthought.

---

### Pitfall 3: Survivorship Bias in Universe Selection

**What goes wrong:**
The stock universe used for backtesting contains only companies that exist today (i.e., are currently in the S&P 500 or still trading). Stocks that went bankrupt, were delisted, or were acquired are excluded. The backtest looks artificially better because it implicitly avoids all the stocks that declined to zero.

**Why it happens:**
Most free data sources return current instruments. Alpaca's historical data API returns data for symbols that currently exist. Developers pull "all S&P 500 constituents" using today's list, not the historically accurate list.

**How to avoid:**
- Obtain a point-in-time index constituent database. At minimum, download the historical S&P 500 constituent list (available from Kaggle, CRSP, or Quandl).
- When backtesting any universe-selection logic, the candidate universe at date `t` must only include stocks that were in the index at date `t`, not today.
- Supplement Alpaca data with a delisted instruments database for full coverage.

**Warning signs:**
- Backtested universe is built by calling `alpaca.list_assets()` today and filtering to tradeable assets.
- No handling of stocks with end dates (delisting) in the data pipeline.
- Win rate in backtests seems implausibly high for long-only strategies.

**Phase to address:**
Data infrastructure phase. The universe management layer must handle point-in-time membership before any signal code is written.

---

### Pitfall 4: Ignoring Transaction Costs and Slippage

**What goes wrong:**
Backtest shows a strategy generating 18% annual returns. After applying realistic slippage and commissions, actual returns drop to 4% — below the S&P 500. Strategies with high turnover (adaptive frequency, news-driven signals) are especially vulnerable because small per-trade leakage compounds.

**Why it happens:**
Alpaca is "commission-free," so developers assume zero trading costs. In reality: bid-ask spread is always present, market orders fill at the ask (not mid), and in paper trading, Alpaca does not simulate slippage at all — every market order fills at the quoted price.

**How to avoid:**
- In backtests: model slippage as 0.05–0.10% per trade (one-way) for liquid large-cap stocks. For small/mid-cap or thinly traded names, use 0.15–0.30%.
- Use limit orders instead of market orders wherever possible — crosses the spread half as much.
- In paper trading: manually apply a slippage haircut to reported P&L. Your actual edge must survive 0.1% slippage per leg.
- Backtest the strategy with a "transaction cost sensitivity" report: what Sharpe ratio does it have at 0%, 0.05%, 0.10%, 0.15% per trade? If it breaks below 0.10%, it has insufficient edge.
- Track turnover explicitly: a strategy trading daily has dramatically higher cost burden than one trading weekly.

**Warning signs:**
- Backtest assumes every order fills at last price.
- Adaptive frequency logic is generating more than 2 round-trip trades per week.
- Paper trading P&L looks better than backtest P&L on the same period (Alpaca paper fills are too favorable).

**Phase to address:**
Backtesting framework phase. The cost model must be a required parameter of every backtest run, not optional.

---

### Pitfall 5: Paper Trading Overconfidence — The Alpaca Simulation Gap

**What goes wrong:**
Strategy performs well in Alpaca paper trading for 3 months. Developer transitions to live capital. Live performance is meaningfully worse due to: slippage not simulated by Alpaca paper, liquidity assumptions that break with real order flow, and the psychological absence of real-money loss pressure during paper trading.

**Why it happens:**
Alpaca's paper trading engine fills orders at quoted prices without modeling queue position, latency, or order size vs available liquidity. Specifically: paper trading does not simulate price slippage from latency, order queue position, price improvement, or regulatory fees. Fills are immediate and often at better prices than live markets would provide.

**How to avoid:**
- Treat Alpaca paper trading as a system integration test (order logic, state management, error handling) — not as a true performance validation.
- The actual performance validation gate must be the walk-forward backtest with realistic cost models applied.
- Define specific go-live criteria beyond "paper trading looked good": minimum 6 months paper trading, Sharpe ratio in paper trading within 20% of backtest Sharpe on same period, maximum drawdown in paper period below 10% (providing buffer to the 20% hard stop).
- When paper trading, manually compute slippage-adjusted P&L as the authoritative metric.

**Warning signs:**
- Paper trading win rate noticeably higher than backtest win rate for the same period.
- All orders filled immediately at market price with no partial fills beyond Alpaca's random 10% partial fill simulation.
- Dashboard shows paper P&L without a slippage-adjusted view.

**Phase to address:**
Paper trading validation phase. Define explicit paper-to-live promotion criteria in the phase success criteria.

---

### Pitfall 6: News Sentiment Signal Over-Reliance and Latency

**What goes wrong:**
News sentiment is implemented as a primary signal and the system attempts to trade on fresh news. In practice: (1) by the time the system ingests and processes an article, market makers and professional traders have already priced it in, (2) sentiment NLP models produce noisy signals with low signal-to-noise ratio, and (3) the model is optimized on historical news-price relationships that may not persist.

**Why it happens:**
The user's correct intuition — that markets are news-driven — collides with the reality that retail-accessible news feeds have seconds-to-minutes latency. Professional firms with faster feeds and co-located infrastructure have already arbitraged away the immediate price impact. What remains is the *drift* effect, not the initial reaction.

**How to avoid:**
- Design news sentiment as a *medium-term filter and bias signal* (days to weeks), not a real-time trade trigger.
- Target the Post-Earnings Announcement Drift (PEAD) effect — stocks continue to drift for weeks after a positive earnings surprise. This is accessible to retail.
- For M&A targets: use sentiment trends over prior months, not same-day reaction trading.
- Do not build around low-latency news trading; the infrastructure cost and professional competition make it unsuitable for this project scope.
- Use news to *filter* the stock universe (prefer stocks with recent positive sentiment trends) rather than as an immediate trade trigger.
- Validate sentiment signals independently: does adding the sentiment signal improve Sharpe ratio on the held-out test set? If not, it's noise.

**Warning signs:**
- Strategy logic: "if positive news, buy immediately."
- Backtests show news signals fire simultaneously with large price gaps (already moved).
- Sentiment accuracy metrics on training data are much higher than on hold-out data.

**Phase to address:**
Signal research phase. Define what role news plays (filter vs trigger) before implementing. Write a signal validation framework that tests each signal's independent contribution.

---

### Pitfall 7: Correlated Positions Amplifying Drawdown

**What goes wrong:**
The system holds positions in 8–10 stocks simultaneously. During a market correction, 7 of them decline together because they are all correlated (same sector, same factor exposure, or simply correlated with SPY). The result: a 5% market move produces a 15–20% portfolio drawdown, breaching the 20% circuit breaker.

**Why it happens:**
Position sizing treats each stock as independent. Risk is calculated per-position, not at the portfolio level. During normal markets, correlations appear manageable; during stress events, correlations spike toward 1.0 across all equities.

**How to avoid:**
- Implement portfolio-level correlation checks before opening new positions.
- Diversify across sectors: limit any single GICS sector to 30% of portfolio.
- Compute conditional correlation during market stress periods in backtests (not just average correlation).
- Position sizing should use portfolio volatility contribution (marginal risk), not just individual position size.
- When VIX is elevated above 25, reduce position sizes across the board as a regime-aware risk control.
- The 20% drawdown limit is a hard stop — also implement a soft warning at 12% drawdown that forces position size reduction.

**Warning signs:**
- All current positions are in tech or growth stocks.
- Correlation matrix shows pairs > 0.7 across most of the portfolio.
- Backtest max drawdown is fine in normal periods but dramatically worse in 2020, 2022 corrections.

**Phase to address:**
Risk management phase (before live trading). Portfolio-level risk controls must be implemented and backtested through at least one market correction period (2022 is a good stress test).

---

### Pitfall 8: Circuit Breaker Implementation Gaps

**What goes wrong:**
The 20% drawdown circuit breaker is implemented — but it only checks at end of day. An intraday flash crash or unexpected news event pushes the portfolio down 22% during market hours. The bot continues placing orders throughout the decline. By the time the EOD check triggers, actual damage is done. Alternatively: the circuit breaker fires, stops trading, but open positions are not closed and the portfolio continues to erode.

**Why it happens:**
Circuit breakers are easy to get conceptually right but difficult to implement correctly. Common gaps: checking drawdown only at periodic intervals, not defining what "halted" means for open positions, no manual override/resume mechanism, no alerting when the breaker fires.

**How to avoid:**
- Check portfolio drawdown before every order submission (not just periodic).
- Define a clear halt protocol: when the breaker fires, (1) cancel all open orders, (2) do not close positions (market orders into panic have terrible fills), (3) alert the user immediately, (4) require manual review and explicit resume.
- Implement tiered thresholds: soft warning at -12% (reduce sizes by 50%), hard halt at -20%.
- Test the circuit breaker explicitly in paper trading with simulated loss scenarios.
- Store circuit breaker state in persistent storage (database/file), not in-memory — a process restart must not silently re-enable trading.

**Warning signs:**
- Circuit breaker only runs in the daily performance report job.
- Circuit breaker state is an in-memory variable that resets on restart.
- No alerting when the circuit breaker fires.
- No tested procedure for manual resume.

**Phase to address:**
Risk management / core trading engine phase. Circuit breakers must be built and tested before any live (or even paper) autonomous trading begins.

---

### Pitfall 9: Strategy Decay Without Detection

**What goes wrong:**
A strategy that consistently generated alpha in paper trading and early live trading begins silently degrading. Performance metrics drift negative over months. Because the system is autonomous and "working," the developer does not notice until the drawdown becomes significant. Alpha decay average costs: 5.6% in the US; strategies based on widely-known technical patterns decay within 3–6 months as arbitrageurs adapt.

**Why it happens:**
Markets are adaptive. When a pattern is exploited at scale, competition erodes the edge. Multi-signal strategies that include widely-published indicators (moving average crossovers, standard momentum) are especially susceptible. There is no built-in mechanism to detect when a strategy has become unprofitable vs simply experiencing a temporary drawdown.

**How to avoid:**
- Implement rolling performance windows: track Sharpe ratio on a rolling 60-day and 30-day basis. Alert if rolling Sharpe drops below 0 for more than 20 trading days.
- Distinguish drawdown from decay: a 10% drawdown in a strategy with consistent signal could be a losing streak; a 10% drawdown accompanied by zero-or-negative rolling Sharpe is evidence of decay.
- Schedule quarterly strategy reviews: re-run walk-forward validation on updated data, compare out-of-sample efficiency to original backtest.
- Monitor the leading indicators: if signal hit rate (predicted direction correct %) drops significantly from backtest, investigate.
- Design strategy code to support hot-swapping: ability to disable individual signals without restarting the system.

**Warning signs:**
- Rolling 60-day Sharpe has been negative for more than 4 weeks.
- Signal accuracy (predicted direction correct) on recent period is below 50% for directional signals.
- Recent trade distribution shows all losses concentrated in specific market conditions (regime shift).

**Phase to address:**
Monitoring and analytics phase, but the metrics must be tracked from day one of paper trading to establish baseline.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Skip slippage modeling in backtest | Faster backtest development | Strategies look far more profitable than they are; promotes wrong strategies to production | Never — must be in v1 backtester |
| Hardcode stock universe as a static list | Avoids building constituent database | Survivorship bias inflates all backtest results | Never for backtesting; acceptable for live trading |
| Use Alpaca paper P&L as sole validation metric | Simpler pipeline | Paper fills are unrealistically favorable; promotes strategies without real edge | Never — must complement with cost-adjusted analysis |
| Single-threaded signal calculation | Simpler code | Signals computed too slowly during multi-stock universe scans | Acceptable in MVP; optimize only if latency is measured as a problem |
| In-memory circuit breaker state | Simpler implementation | Breaker resets on process restart, allowing unlimited losses after crash | Never — persist to disk/DB |
| Market orders for all trades | Simpler order logic | Consistent adverse fills, amplifies slippage costs | Never for normal entries; acceptable for emergency exits only |
| No out-of-sample holdout during development | Can use all data for signal tuning | Cannot honestly evaluate strategy quality; all metrics are in-sample | Never for strategies being considered for real capital |

---

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Alpaca API keys | Using paper keys against live endpoint or vice versa | Paper: `paper-api.alpaca.markets`. Live: `api.alpaca.markets`. Keys are environment-specific and will return auth errors if crossed. |
| Alpaca market data | Assuming real-time SIP data is included in free tier | Free tier provides IEX feed (15 min delayed, limited symbols). Real-time SIP requires paid subscription. Verify data tier before building latency-sensitive logic. |
| Alpaca rate limits | Hammering the REST API for every tick | 200 requests/minute limit. For real-time pricing, use the WebSocket streaming API, not polling REST. |
| Alpaca order fills | Expecting immediate fill confirmation | Order status transitions asynchronously. Subscribe to order update stream; do not poll order status in a tight loop. |
| Alpaca fractional shares | Mixing fractional and whole-share order logic | Fractional orders must use `TimeInForce.DAY` only. Market orders on fractional shares have different validation than whole-share orders. |
| PDT rule (Pattern Day Trader) | Executing 4+ day trades in 5 business days with under $25K equity | Alpaca enforces PDT protection. For accounts under $25K, the system should track day trade count and avoid breaching the limit. |
| News data APIs | Treating article timestamp as signal generation time | Ingest timestamp differs from article publication time. Use the article ingest/publish time; confirm it is earlier than the trade signal time. |
| Historical data splits/dividends | Using raw price series without corporate action adjustment | Unadjusted prices create false signals at split/dividend dates (apparent 50% drop = stock split). Always use adjusted close for signal calculation; verify adjustments are point-in-time. |

---

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Loading full historical dataset into memory | Works fine with 2 years of data, fails silently on 10 years | Stream data in windows; use chunked pandas reads or database queries | Around 5–10 years of minute-bar data for 500 symbols (~10GB+) |
| Synchronous signal calculation for large universe | Loop over 200 stocks takes 30 seconds per bar | Vectorize with pandas/numpy across all symbols simultaneously | At ~50 symbols with complex signal logic |
| Recalculating all signals on every tick | High CPU, slow signal loop | Cache intermediate computations; only update signals when new bar completes | At ~20 symbols with tick-level updates |
| Database writes per trade event | Fine at low frequency | Batched inserts dramatically faster | Above ~100 events/second (not relevant at this project scale but plan for batch writes) |
| Backtest simulation with Python loops per bar | Works for 100 symbols, 1 year | Vectorized operations on full matrix are 100x faster | At 500 symbols, 5 years of data |

---

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Hardcoding Alpaca API keys in source code | Keys committed to git, exposed to anyone with repo access; enables unauthorized trading and withdrawal | Use environment variables or a secrets manager; never commit `.env` files; add `.env` to `.gitignore` before first commit |
| Using live API keys during development | Accidental real trades while testing | Maintain strict environment separation; develop exclusively against paper endpoint; use separate key variables `ALPACA_PAPER_KEY` vs `ALPACA_LIVE_KEY` |
| No authentication on dashboard | Anyone on the network can view positions and trigger monitoring endpoints | Add HTTP basic auth or session auth to the dashboard even for personal use; positions and P&L are sensitive |
| Logging trade orders with full account details | Log files contain sensitive financial data | Mask account numbers and key fragments in logs; avoid logging raw API responses that include account info |
| No HTTPS on dashboard | Positions viewable in plaintext on local network | Use HTTPS even locally; at minimum restrict dashboard to localhost binding |

---

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Dashboard shows cumulative P&L only | Cannot distinguish strategy alpha from market beta (everything goes up in bull market) | Show P&L vs S&P 500 benchmark on same chart from day one |
| No circuit breaker status on dashboard | User doesn't know if system is halted vs actively trading | Prominent system status indicator: ACTIVE / HALTED / PAPER / LIVE |
| Signal explanations missing from trade history | Cannot tell why a trade was made; impossible to debug or improve | Log the signal scores and weights that triggered each trade decision |
| Drawdown shown as absolute dollar value only | $2,000 loss means different things on a $10K vs $100K portfolio | Show drawdown as percentage of portfolio always; add the 20% hard stop as a visual threshold line |
| No alerting for critical events | Circuit breaker fires, system halts, user discovers days later | Push notifications (email or SMS) for: circuit breaker trigger, system errors, daily P&L summary |

---

## "Looks Done But Isn't" Checklist

- [ ] **Backtester:** Often missing slippage cost model — verify that every backtest run requires a `slippage_bps` parameter and applies it.
- [ ] **Backtester:** Often missing survivorship bias protection — verify the universe at each date `t` uses only stocks that existed at date `t`.
- [ ] **Backtester:** Often missing out-of-sample holdout — verify that a never-touched test period exists and backtest results are reported separately for in-sample and out-of-sample.
- [ ] **News signal:** Often looks done when sentiment score is computed but timing is wrong — verify article ingestion timestamp is strictly before the trade signal timestamp in every test case.
- [ ] **Circuit breaker:** Often looks done as a daily check — verify it runs on every order submission attempt, not just in the daily report.
- [ ] **Circuit breaker:** Often missing persistence — verify breaker state survives a process restart (check database/file storage).
- [ ] **Alpaca integration:** Often crossed paper/live environments — verify environment variable names are distinct and cannot be accidentally swapped.
- [ ] **Position sizing:** Often missing portfolio-level correlation check — verify opening a new position checks sector concentration and portfolio correlation, not just individual position size.
- [ ] **Strategy decay monitoring:** Often implemented as P&L tracking only — verify rolling Sharpe ratio is tracked and alerts fire when it goes persistently negative.
- [ ] **Dashboard:** Often missing benchmark comparison — verify S&P 500 return is displayed alongside portfolio return from the same start date.

---

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Discovered lookahead bias after building strategy | HIGH | Rebuild data pipeline with point-in-time enforcement; re-run all backtests from scratch; prior results are invalid |
| Overfitted strategy deployed to paper trading | LOW | Treat as a learning exercise; rebuild with walk-forward validation; no capital lost if in paper trading |
| Survivorship bias in universe | MEDIUM | Obtain historical constituent data; rebuild universe layer; re-run backtests; strategies may look worse but are now honest |
| Circuit breaker missed intraday drawdown | HIGH if live, LOW if paper | Add pre-order drawdown check; add intraday portfolio valuation loop; audit what trades occurred during the gap |
| News signal with lookahead bias | MEDIUM | Audit all timestamps in news pipeline; add strict temporal validation tests; re-run signal backtests |
| Strategy decay undetected for months | MEDIUM | Stop trading; run fresh walk-forward validation to confirm decay; rebuild or disable decayed signals |
| Alpaca paper keys used on live endpoint | HIGH | Immediately revoke both key sets; audit all trades placed; contact Alpaca support |

---

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Lookahead bias | Data infrastructure / Backtesting engine phase | Temporal boundary tests pass; canary test where future data is deliberately injected should fail |
| Overfitting | Backtesting engine phase | Walk-forward validation framework exists; hold-out test set documented and untouched |
| Survivorship bias | Data infrastructure phase | Universe at date `t` matches historical constituent records for that date |
| Ignoring transaction costs | Backtesting engine phase | Every backtest result shows slippage-adjusted metrics; slippage sensitivity report exists |
| Paper trading overconfidence | Paper trading / validation phase | Go-live criteria written and signed off before paper trading begins |
| News sentiment over-reliance | Signal research phase | Signal contribution tested independently; news used as filter not trigger |
| Correlated positions | Risk management phase | Portfolio correlation check runs before every position open; stress test through 2022 drawdown period |
| Circuit breaker gaps | Risk management / core trading engine phase | Breaker tested with simulated loss scenario; state persistence verified on restart |
| Strategy decay | Monitoring / analytics phase | Rolling Sharpe tracked from day 1; alerting configured; quarterly review scheduled |

---

## Sources

- Alpaca official documentation: [Paper Trading docs](https://docs.alpaca.markets/docs/paper-trading), [Common API Errors](https://alpaca.markets/learn/how-to-fix-common-trading-api-errors-at-alpaca)
- [Alpaca Community Forum — Slippage paper vs real](https://forum.alpaca.markets/t/slippage-paper-trading-vs-real-trading/2801)
- [Medium — Stop Faking Your Results: Common Backtesting Pitfalls](https://medium.com/algorithmic-and-quantitative-trading/stop-faking-your-results-the-most-common-backtesting-pitfalls-to-avoid-f8dd94d1ca8e)
- [Medium — Common Pitfalls in Backtesting for Algorithmic Traders](https://medium.com/funny-ai-quant/ai-algorithmic-trading-common-pitfalls-in-backtesting-a-comprehensive-guide-for-algorithmic-ce97e1b1f7f7)
- [Backtesting Biases — auquan on Medium](https://medium.com/auquan/backtesting-biases-and-how-to-avoid-them-776180378335)
- [Walk-Forward Optimization — QuantInsti](https://blog.quantinsti.com/walk-forward-optimization-introduction/)
- [Alpha Decay — Maven Securities](https://www.mavensecurities.com/alpha-decay-what-does-it-look-like-and-what-does-it-mean-for-systematic-traders/)
- [Strategy Decay Detection — Vertox Quant](https://www.vertoxquant.com/p/strategy-decay-detection)
- [Why Most Trading Bots Lose Money — ForTraders](https://www.fortraders.com/blog/trading-bots-lose-money)
- [Risk Management for Algo Trading — LuxAlgo](https://www.luxalgo.com/blog/risk-management-strategies-for-algo-trading/)
- [Systemic Failures in Algorithmic Trading — PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8978471/)
- [NLP Stock Return Prediction — Stanford CS224N](https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1254/final-reports/256968470.pdf)
- [Limitations of News Sentiment Analysis — SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5086825)
- [Bridging the Backtest-to-Live Gap — Impact Wealth](https://impactwealth.org/bridging-the-gap-why-backtested-strategies-fail-in-live-trading/)

---
*Pitfalls research for: Autonomous algorithmic trading platform (AlgoTrader)*
*Researched: 2026-04-15*
