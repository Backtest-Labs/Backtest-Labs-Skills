---
name: backtestlabs-reading-backtest-results
description: Reviews a completed Backtest Labs backtest, or explains one of its metrics, validations or charts. Use when the user asks how a backtest did, what a number means, whether a result holds up, how it compares with buy and hold, or to see a chart. Not for building a strategy (backtesting-a-strategy), diagnosing individual trades (trade-log-forensics), running the full validation suite (robustness-audit) or trades made outside Backtest Labs (analyzing-uploaded-trades).
---

# Reading backtest results on Backtest Labs

`get_results` gives the overview and its sections, `get_trades` the trade log, `get_chart` the charts and `read_docs` the documentation. `units` in each answer defines its values, and `notes` says why one is null. Every ticker is its own backtest with its own cash.

## Mode 1: review a run

Stop as soon as the user's question is answered.

1. **Find the run** with `list_runs`. Take the one the user names, else the newest.
2. **Check it is valid** with `get_results` and the run id: `warnings`, each ticker's `coverage`, and which validations ran. If a benchmark started late, say that the excess return compares different periods.
3. **Headline per ticker:** return against the benchmark, CAGR, max drawdown, Sharpe, closed trades, win rate, profit factor, expectancy, cost drag, average leverage.
4. **`summary` section** for gross against net return, each cost, win and loss sizes, streaks, SQN and `data_sufficiency`.
5. **`periodic_returns`** for whether a few months or years carried the return.
6. **`drawdowns`** for the ten deepest, how long they lasted and whether one is still open.
7. **`trade_analysis`** for holding periods and capacity. If `largest_win` is a large share of `total_pnl`, sum the closing fills in `get_trades` and say how many trades make the whole profit.
8. **Validations** from their overview blocks, with `references/validations.md`. Read a full section only when the question needs its rows.
9. **Charts** only when a shape answers better than a number. Prefer `visuals` false, which returns the data as text.

## Mode 2: explain

For a metric or a validation, answer from `references/metrics.md` or `references/validations.md`, using the run's own numbers. For a chart or an engine rule, read its page with `read_docs` (ids in `references/docs-map.md`) and answer from that. `references/engine-rules.md` has the engine facts that change how a result reads.

## Traps

- **Annualized figures on a short run** can be very large. Quote the number of bar returns behind them (`data_sufficiency.data_points`), and only compare runs on the same interval.
- **Sharpe with few trades.** Sharpe counts bars. Quote the closed trades and SQN beside it.
- **A high win rate** can still lose money when the payoff ratio is below 1. Expectancy and profit factor show the sign.
- **One trade carrying the profit.** Compare `largest_win` with `total_pnl`. A null profit factor means no trade lost.
- **One year carrying the return** shows the strategy in one kind of market.
- **A few trades carrying the return.** Say how many trades the profit rests on.
- **Hold-out halves** are separate backtests that start flat, so they don't add up to the whole run. Check for a trade open on `split_date`.
- **Monte Carlo and Trade Sequence "actual" figures** only see closed trades, so they can differ from the summary's.
- **Exposure.** `average_leverage` 0.4 means 40% invested on average. Read the return beside it.
- **Benchmarks** start from the same cash. One that started late covers a shorter period.
- **Drawdown in money and in percent** can fall on different bars. Quote the one asked for.

## Hand-off map

| What the numbers show | Skill to run next |
|---|---|
| Losses cluster in time, or a few drawdowns hold most of the loss | trade-log-forensics |
| Winners give back most of their best profit | exit-engineering |
| Good headline numbers but few validations ran | robustness-audit |
| Parameter sensitivity spikes, or "which period is best" | walk-forward-parameter-selection |
| The user wants to run it elsewhere | porting-and-exporting-code |
| The user wants to run it on live prices | paper-trading-a-strategy |
| A metric looks wrong against the trades or costs | the `summary` section, gross against net |

## Report template (review mode)

```
Run: <strategy name>, <tickers> vs <benchmarks>, <interval>, <period>; <warnings or "no warnings">
Validity: coverage <traded/period bars per ticker>; validations that ran: <list>; skipped: <list with reason>
<ticker>:
  Return <x>% (buy and hold <y>%, <excess> pp); CAGR <x>%; max drawdown <x>% (<days> days, <ongoing?>)
  Sharpe <x> / Sortino <x> / Calmar <x>; volatility <x>%; from <n> bar returns
  <n> closed trades: win rate <x>%, profit factor <x>, payoff <x>, expectancy <money>, SQN <x>; streaks <w>/<l>
  Costs: gross <x>% to net <x>%; <largest cost>
  Concentration: <best year's share of P&L>, <losing years>; <top n trades = x% of total P&L>
  Validations: <one line each>
How to read it: <two or three sentences on what these numbers do and do not show>
Open questions: <what a next skill would answer>
```

Report what the numbers show. Give no verdict on whether to trade it and no sizing advice.

## References

- `references/metrics.md`: the summary values and how to read them.
- `references/validations.md`: the ten validations, what each answers and the fields to read.
- `references/charts.md`: which chart answers which question.
- `references/engine-rules.md`: engine facts that change how a result reads.
- `references/docs-map.md`: `read_docs` page ids by topic.
