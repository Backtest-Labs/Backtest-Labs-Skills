---
name: backtestlabs-paper-trading-a-strategy
description: Starts paper trading a saved, backtested Backtest Labs strategy after checking the plan's limit, the price and the lock it puts on the strategy, then reads a running or stopped session ticker by ticker and compares it with the strategy's own backtest (trade count, win rate, average win and loss, drawdown) with the sample size stated beside every figure. Use when the user asks to paper trade, forward test or run a strategy live on simulated money, asks how a paper trading session is doing, whether it matches the backtest, or wants to stop one. Not for building or backtesting the strategy (backtesting-a-strategy), reading a backtest by itself (reading-backtest-results) or trades made outside Backtest Labs (analyzing-uploaded-trades).
---

# Paper trading a strategy on Backtest Labs

A paper trading session is the saved strategy run forward on live prices, bar by bar, with the backtest engine's own fills, costs and position sizing. Nothing goes to a broker. Each ticker trades an account of its own, as in a backtest, so every figure is per ticker and there is no combined result. The tools start, list, read and stop a session; what they do not do is tell the user what starting commits them to, or set a session's few live trades beside the backtest they came from. That is this skill.

## Before starting

1. **The strategy.** `list_strategies` or the id the user gave; `get_strategy` for its tickers, interval and `revision`. One asset class per strategy, any interval.
2. **Whether it can start.** `list_paper_trading` with `strategy_id`: `backtested` false means the saved configuration has no completed backtest, and a start is refused until `run_backtest` completes one (backtesting-a-strategy). A session of this strategy already `running` means a second start is refused; read that one instead.
3. **The limit and the price.** `get_account`: `paper_trading` gives `limit` and `running`. At the limit a start is refused, so say which sessions are running and let the user choose one to stop. On Pay-Per-Run there is no limit and each running strategy is paid for by the month from the balance: read `wallet.paper_month_price` and the balance, and tell the user the price before starting. A stop returns the unused part of the month. On Free a session is stopped after 90 days.
4. **Say what a start does, then ask.** While the strategy is paper trading it cannot be changed or deleted; it can still be backtested as saved. If the user wants to keep editing, save a copy first (`create_strategy` with the document) and paper trade one of the two. The session runs the strategy exactly as saved, from the first bar of the day it starts: the UTC day for a crypto pair, the exchange's trading day for a stock, the next session's first bar when a stock is started on a weekend or holiday or before its session opens.
5. **Start.** `start_paper_trading`. Report `session_id`, `tickers`, `interval`, `charged` when it is not null, and the `revision` to send with the strategy's next update.

## Reading a session

`get_paper_trading` with the `session_id` alone, then per ticker:

- **Where it stands.** `first_bar_time` null means no bar has been run yet (a stock waiting for its session); say when the session opens rather than reporting zeros. `checked_through` is the last final bar the strategy ran over. `failing_since` not null means the ticker's checks are failing since that time; report it first.
- **Confirmed and provisional.** A signal on one bar fills at the next bar's open. The trade shows under `provisional` as soon as that bar opens and moves to the confirmed log when the bar's data is final (seconds to a few minutes for crypto, about 15 minutes for a stock's intraday bar, after the day for a stock's daily and longer bars). `stats` counts both. Say which trades are still provisional; one can still change until it is confirmed.
- **The trade log.** `get_paper_trading` with `ticker` pages the confirmed log in `get_trades`' columns. It has no RUN rows. trade-log-forensics' per-fill formulas apply to it; its `get_results` steps do not, since a session has no results sections.
- **Strategies that read volume, and stock strategies with an Earnings Event.** `reads_volume` true: a trade is listed once its signal bar is final, on the bar it belongs to. `earnings_after_filing` true: trades around a report are placed after the filing, on the bar they belong to, and the session is run again from its first bar. Tell the user before they read a missing trade as a fault.

## Comparing with the backtest

The backtest is the strategy's own record on the same ticker: `list_runs` for the strategy's latest completed run, `get_results` overview and the ticker's `summary`. Compare per ticker, never across tickers, and put the session's sample size beside every figure.

1. **How long it has run.** Session years = `stats.bars` ÷ `stats.bars_per_year`. A week of 1-hour bars and a week of daily bars are very different samples; state the bars and the closed trades.
2. **Trade count.** Backtest trades per year = `closed_trades` ÷ the years between the run's first and last day. Expected so far = that × session years. Report expected beside `stats.closed_trades`. With an expectation under about 5, any count from 0 to double is unremarkable; say so.
3. **Win rate.** With n = `stats.closed_trades` and p = the backtest's `win_rate_pct` ÷ 100, the wins a strategy behaving like its backtest would show lie within about n·p ± 2·√(n·p·(1−p)). Report the session's `winning_trades` against that range. Under about 30 closed trades the range is wide enough to hold almost any result; report the range and stop there.
4. **Size of wins and losses.** `stats.average_win` and `stats.average_loss` beside the backtest's `average_win` and `average_loss`, and `stats.profit_factor` beside `profit_factor`, each with its trade count. One large trade moves an average of five; name the `largest_win` and `largest_loss` when either is more than half the total.
5. **Drawdown.** `stats.max_drawdown_pct` and `stats.current_drawdown_pct` beside the backtest's `max_drawdown_pct`. The `summary` section gives the backtest's usual depths (`avg_drawdown_pct` over the bars below a peak, `p95_drawdown_pct` that the deepest 5% of its bars reach): say where the session's drawdown sits against them. A session drawdown deeper than the backtest's maximum is worth stating plainly; a shallower one after a few weeks says little.
6. **Costs.** `stats.total_costs` ÷ `stats.fills` beside the backtest's (`total_commissions` + `total_slippage` + `total_borrow_cost` + `total_margin_interest`) ÷ `fills`, from its `summary` section. Live volume differs from historical volume, so volume-based slippage will not match to the cent.

The risk figures (`cagr_pct`, `sharpe_ratio`, `sortino_ratio`, `calmar_ratio`, `annualized_volatility_pct`) are null until the session has the bars their formulas take, and an annualized figure from a few days of bars is mostly noise. Report them with `bars`, and prefer the comparisons above until the session has run for a meaningful share of the backtest's period.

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

`stop_paper_trading` sells any open position at the current price (a short is bought back) and cannot be undone: a new start is a new session with a new account. Say that, and what is open, before stopping. The last five stopped sessions of a strategy are kept and read the same way; `stop_reason` says why one ended (`user`, `plan_change`, `inactive`, `time_limit`, `funds`).

Report what the session shows and how it sits beside the backtest. No verdict on whether to trade it with real money, and no sizing advice.
