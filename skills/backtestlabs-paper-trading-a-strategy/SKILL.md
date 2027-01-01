---
name: backtestlabs-paper-trading-a-strategy
description: Starts, reads and stops paper trading of a saved Backtest Labs strategy, and compares a session with the strategy's own backtest. Use when the user asks to paper trade, forward test or run a strategy live on simulated money, asks how a session is doing or whether it matches the backtest, or wants to stop one. Not for building or backtesting the strategy (backtesting-a-strategy), reading a backtest by itself (reading-backtest-results) or trades made outside Backtest Labs (analyzing-uploaded-trades).
---

# Paper trading a strategy on Backtest Labs

A session runs the saved strategy forward on live prices, with the backtest's own fills, costs and sizing. Nothing goes to a broker. Each ticker trades its own account, so every figure is per ticker.

## Before starting

1. **The strategy.** Find it with `list_strategies` and read its tickers, interval and `revision` with `get_strategy`.
2. **Whether it can start.** Call `list_paper_trading` with `strategy_id`. If `backtested` is false, backtest it first (backtesting-a-strategy). If a session is already running, read that one.
3. **The limit and the price.** In `get_account`, `paper_trading` gives the limit and how many are running. At the limit, show the running sessions and let the user pick one to stop. On Pay-Per-Run there is no limit: tell the user `wallet.paper_month_price` and the balance. On Free a session stops after 90 days. On every other plan a session stops after 90 days without being viewed, and reading it with `get_paper_trading` counts as a view.
4. **What a start does.** Tell the user the strategy can't be edited or deleted while it runs. To keep editing, save a copy first and paper trade one of the two. The session starts from the first bar of the day: the UTC day for crypto, the exchange's trading day for a stock, or the next session when the market hasn't opened.
5. **Start** with `start_paper_trading`. Report the tickers, the interval and `charged`, and keep the new `revision` for the next update.

## Reading a session

Call `get_paper_trading` with the `session_id`, then go ticker by ticker:

- **Where it stands.** If `failing_since` is set, report it first. If `first_bar_time` is null, no bar has run yet: say when the market opens instead of reporting zeros. `checked_through` is the last final bar.
- **Confirmed and provisional.** `stats` counts both. Say which trades are provisional, because they can still change.
- **The trade log.** Add `ticker` for the confirmed log, in the columns of `get_trades`. The per-fill formulas of trade-log-forensics work on it.
- **Late trades.** With `reads_volume` true, a trade is listed once its signal bar is final. With `earnings_after_filing` true, trades around a report are added after the filing. Say so before the user takes a missing trade for a fault.

## Comparing with the backtest

Use the strategy's latest completed run (`list_runs`) and its `summary` section (`get_results`). Compare the same ticker, and put the number of trades beside every figure.

1. **How long it has run.** Years = `stats.bars` ÷ `stats.bars_per_year`. State the bars and the closed trades.
2. **Trade count.** Expected = the backtest's closed trades per year × the session's years. When under about 5 are expected, anything from 0 to double is normal.
3. **Win rate.** With n = `stats.closed_trades` and p = the backtest's `win_rate_pct` ÷ 100, the wins to expect are about n·p ± 2·√(n·p·(1−p)). Under about 30 trades that range holds almost any result, so give the range and stop there.
4. **Size of wins and losses.** Set `average_win`, `average_loss` and `profit_factor` beside the backtest's. Name `largest_win` or `largest_loss` when it is more than half the total.
5. **Drawdown.** Set `max_drawdown_pct` and `current_drawdown_pct` beside the backtest's `max_drawdown_pct`, `avg_drawdown_pct` and `p95_drawdown_pct`. Deeper than the backtest's maximum is worth stating. Shallower after a few weeks says little.
6. **Costs.** Cost per fill = `stats.total_costs` ÷ `stats.fills`, against the backtest's (`total_commissions` + `total_slippage` + `total_borrow_cost` + `total_margin_interest`) ÷ `fills`. Live volume differs, so slippage won't match exactly.

CAGR, Sharpe, Sortino, Calmar and volatility from a few days of bars are mostly noise. Quote them with `bars`, and rely on the comparisons above.

## Comparison table

```
                         backtest        session        note
period / bars
closed trades            (per year)      (expected n)
win rate %                               (range for n)
average win / loss
profit factor
max drawdown %                           (current %)
cost per fill
provisional trades       n/a
```

## Stopping

Before `stop_paper_trading`, tell the user what is open: it is closed at the current price, and a new start is a new session. The last five stopped sessions of a strategy stay readable, and `stop_reason` says why each ended.

Report how the session compares with the backtest. Give no verdict on trading it with real money and no sizing advice.
