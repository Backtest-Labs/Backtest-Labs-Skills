---
name: backtestlabs-exit-engineering
description: Finds stop loss, profit target and trailing stop levels for a Backtest Labs strategy from its own trades (MAE and MFE), adds the exit to a copy and compares the two backtests. Use when the user asks where to put a stop, how wide a target should be, whether a trailing stop helps, or how to cut losers without clipping winners. Not for finding where losses come from (trade-log-forensics) or sweeping a parameter (walk-forward-parameter-selection).
---

# Exit engineering on Backtest Labs

Each closed trade records how far it went against the position (MAE) and in its favor (MFE). A stop belongs where losers go and winners rarely do. A target belongs where winners reach and rarely pass. Measure that, estimate the effect, then let a backtest decide.

## Workflow

1. **Baseline.** Find the run with `list_runs`, read its overview and `summary` with `get_results`, and the document with `get_strategy`. Say which run you used. Under about 30 closed trades there is too little to set a level: describe the trades and stop.
2. **Trade table.** Fetch every page of `get_trades` and keep the closing fills (SELL, SHORT_COVER). Compute MAE%, MFE% and return in percent of entry cost with the formulas in `references/mae-mfe-method.md`. Compute from saved files where you can.
3. **Stop from MAE.** Try the winners' 75th and 90th percentile MAE% as the stop. For each, close every trade that went past it at the stop, and total the change, the winners lost and the losers cut. Then check how much of the gain the three largest changes carry, and whether both halves of the trades show it. Prefer the level with the best total that loses few winners and passes both checks. The Stop Loss node fires on a close and fills at the next open, so real stops are fewer and deeper than the estimate.
4. **Target from MFE.** Try the winners' 50th and 75th percentile MFE%. Close every trade that reached it at the target, and total the same way.
5. **Trailing stop from give-back.** Give-back is MFE% minus the return. Try the winners' median give-back and the losers' median MFE%.
6. **Choose one exit.** Take the stop, or the trailing stop when the problem is give-back. Adding several at once hides which one worked.
7. **Build the copy** with `references/exit-graphs.md`, using `percentage` levels, and save it with `create_strategy` as `<name> + stop <s>%`.
8. **Run and compare.** Backtest the copy and fill the table below for both. A stop can add trades when the entry fires again, so read `closed_trades` and `cost_drag_pp` beside the return.
9. **Confirm it.** The level was chosen on the same trades it is judged on. Compare both hold-outs, or sweep the level with walk-forward-parameter-selection (`stop_value`, `target_value`, `trail_value`).

## Comparison table

```
                      baseline     with <exit>     change
closed trades
win rate %
payoff ratio
expectancy
profit factor
total return %        (gross %)    (gross %)
cost drag pp
max drawdown %
Sharpe / Sortino
median MFE captured (winners)
hold-out OOS Sharpe change %
```

Put the estimate beside the actual change. The difference is what the estimate can't see.

## What the estimate ignores

- A stop fills at the next open after the close that crossed it, so a gap makes the loss larger. A low that touches the level without a close past it does nothing.
- The exit fill counts in MAE and MFE, so a trade that left on a gap shows an extreme no stop or target could have caught.
- The level is measured from the signal bar's close, one bar before the fill.
- After a stop the entry can fire again.
- Entries merged into one position share one MAE and MFE.
- Max Hold (`execution.holding_periods`) needs no node. Consider it when losers are held much longer than winners.

Report what the trades show and what the backtest changed. Give no verdict on whether to trade it and no sizing advice.

## References

- `references/mae-mfe-method.md`: the formulas, the percentiles and the estimates.
- `references/exit-graphs.md`: the wiring and settings for each exit.
