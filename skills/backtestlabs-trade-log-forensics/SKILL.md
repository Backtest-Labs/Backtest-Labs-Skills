---
name: backtestlabs-trade-log-forensics
description: "Diagnoses where a Backtest Labs strategy's edge leaks by computing, from the full trade log and the drawdown table, what no tool reports directly: exit quality from favorable excursion captured, entry quality from adverse excursion on winners against losers, the cost share of profit, loss streaks, losses by holding time and the trades behind each underwater period. Use when the user asks why a strategy lost money, what went wrong in a period, where the losses come from, whether entries or exits are the problem, or which trades caused the drawdown, of a backtest or of a Trade Analyzer upload (trades made outside Backtest Labs). Not for setting stop and target levels (exit-engineering) or for the validation suite (robustness-audit)."
---

# Trade-log forensics on Backtest Labs

The trade log is the one artifact that shows every fill with its adverse and favorable excursion, R multiple, holding time and costs. Reading it in aggregate localizes a problem to entries, exits, costs, regime or sequence. The arithmetic is yours to do on the rows; nothing below is estimated from a chart.

## Workflow

1. **Get the run and its context.** `list_runs` for the run id if not given; when two runs carry the same or near-identical strategy names, take the one the user described (tickers, period) and otherwise the newest, and say which. `get_results` with the run id for the overview (closed trades, win rate, profit factor, expectancy, cost drag, max drawdown), then the `summary` section (gross against net return, the drag lines, streaks, largest win and loss, `total_pnl`) and the `drawdowns` section (the ten deepest underwater periods with dates). The overview does not show the risk anchor; when R units matter, read `portfolio.risk_anchor` from `get_strategy` on the run's `strategy_id`.
2. **Fetch the whole trade log.** `get_trades` returns 200 rows a page, the run's RUN rows first (its settings, one fact a row), then the rest ordered by position chain then time, with dividend and carrying-cost rows ahead of the numbered chains. Read `pages` from page 1 and fetch every page before computing anything. Parse the CSV by the `columns` list. Where the session can write files and run code, save each page's `csv` text to a file as it arrives and compute from the files rather than retyping rows; a run of 150 trades is 300 rows.
3. **Build the closed-trade table** from the rows whose `action` is SELL or SHORT_COVER (each is a closing fill with `realized_pnl`, `pnl_pct`, `r_multiple`, `holding_period_hours`, `mae_value`, `mfe_value`). Pair each with the entry fills of its `chain_id` for the costs. `references/derivations.md` gives each formula; the ones used most:
   - entry cost = `realized_pnl` / (`pnl_pct` / 100); average entry price = `price` minus `realized_pnl` / `quantity` on a long
   - MAE% = |`mae_value`| / entry cost x 100; MFE% = `mfe_value` / entry cost x 100
   - initial risk = `realized_pnl` / `r_multiple`; MAE in R = |`mae_value`| / initial risk
   - MFE captured = (`realized_pnl` + `commission`) / `mfe_value` when `mfe_value` is above 0; it is at most 1, since the exit fill is the excursion's last point
   - chain cost = sum of `commission` + `slippage` over every fill of the chain, already inside `realized_pnl`; add it back for the zero-cost figure, never subtract it again
4. **Compute the diagnostics** in `references/diagnostics.md`: the five groups (exits, entries, costs, time and regime, sequence), each with the numbers that define it and the reading that follows. Show the working: counts, sums and percentiles, not adjectives.
5. **Attribute the drawdowns.** For each of the deepest underwater periods, sum `realized_pnl` of the closing fills whose `timestamp` falls inside it and list the largest contributors with their MAE, MFE and holding time. A drawdown made by one chain is a sizing or a stop question; one made by twenty small losses is a regime or frequency question.
6. **Cross-check with what the run already computed.** `market_regime` under the overview's validations gives total return by trend and volatility regime; `trade_sequence` gives the odds of the loss streak; the `trade_distribution` charts (`get_chart`, `visuals` false) give the MAE/MFE scatter and the duration-against-payoff series as text if the user wants the shape.
7. **Report** with the template: the finding per group, the evidence, and the node-level change each finding points to. Hand off: exit levels to exit-engineering, a gate on regime to backtesting-a-strategy (Direction Filter, Volatility Regime), parameter questions to walk-forward-parameter-selection.

## What the groups mean

| Group | The symptom in numbers | Points to |
|---|---|---|
| Exits | median MFE captured below about 0.5 on winners; losers with MFE% above their final loss (they were up, then closed down) | a target or trailing exit; an earlier signal exit |
| Entries | winners' MAE% distribution close to losers'; most winners dip deep before recovering | entries early or at the wrong place; a confirmation (And with a second condition) or a cross instead of state trigger |
| Costs | chain cost over gross profit above about 0.3; slippage drag a large share of gross return; many trades near zero P&L | fewer trades (a filter), larger average move per trade, a lower participation |
| Time and regime | losses concentrated in a few months or in one regime cell; losers held much longer than winners | a regime gate; a Max Hold; a time stop |
| Sequence | the loss streak at or above the Trade Sequence p95; a drawdown made by consecutive losers of similar size | sizing against the streak, not a signal change |

A legitimate quiet stretch with no trades is data, not a bug. A zero-trade window is reported as such.

## An uploaded trade list

The same diagnostics run on a Trade Analyzer upload (a list of trades made outside Backtest Labs, stored by analyzing-uploaded-trades), with these differences:

1. **Context.** `list_uploads` for the upload id if not given; when several uploads carry the same file name, take the one the user described and otherwise the newest (the list is newest first), and say which. `get_upload_results` with the id for the overview: read `validity` first (`basis` `closed_trades` means the trades were booked at their exits with no price data behind them), then the headline. Then the `trade_distribution` section (wins, losses, expectancy, largest win and loss, streaks) and the `drawdowns` section (the ten deepest underwater periods).
2. **The table is already built.** `get_upload_trades` returns one row per closed trade, in the order they closed, 200 rows a page: `pnl` (net), `return_pct`, `commission`, `slippage`, `swap`, `mae`, `mfe` (both in money), `holding_hours`, with the entry and exit time and price. There are no fill rows to pair and no `chain_id`. Fetch every page before computing.
3. **Formulas on these columns.** Entry cost = `quantity` x `entry_price`, times the symbol's `point_value` (the overview's `symbols`); `return_pct` is rounded to 2 decimals, so never divide by it. MAE% = |`mae`| / entry cost x 100; MFE% = `mfe` / entry cost x 100. MFE captured = `pnl` / `mfe` when `mfe` is above 0; it is after the trade's costs, so add `commission` back and take `swap` off, where the file gives them, for the capture before costs. Leave `slippage` out of that: a file can hold it inside its fill prices. For the cost share of profit, the figure the Costs row's 0.3 is held against, read the `cost_stress` section when it ran: `costs_paid` / `net_profit_before_costs` under its `details`. It replays the trades at the upload's sizing, so it can differ from the columns' sums; with no Cost Stress, sum the cost columns over the sum of `pnl` plus those costs and say it is unsized. Holding buckets are on `holding_hours`: up to 24, over 24 to 120, over 120 to 480, longer.
4. **What an upload cannot answer.** There is no `r_multiple` and no risk anchor, so nothing is in R. An empty cell is a value the trade does not have, and `notes` says why a column is empty on every row: a list with no price data behind it has `mae` and `mfe` only when the file gives them, so the exits and entries groups may have nothing to compute. Say which groups could not be computed and why. On price data, `mae` and `mfe` are measured on bars at the upload's `interval` (`parameters`), from the entry bar up to the exit bar, and close at the trade's own move: a trade that opens and closes inside one bar has no excursion beyond its own result, so a capture of 1 there is the bar size, not exit timing. When many trades are shorter than a bar, say so and that a shorter interval would measure them.
5. **Drawdowns.** The `drawdowns` section lists each underwater period with `start_date` and `end_date` (its recovery, or the last bar when still underwater) and no trough of its own; on a daily grid both are dates at midnight, so compare by calendar day. A recovered period's trades net to about zero by construction: for what made the drawdown, take the trades from the start to its lowest point, which is `statistics.max_drawdown_date` for the deepest period and the lowest running sum of `pnl` inside the period for the others. With `validity.basis` `bars` the equity also carries the open trades' unrealized P&L, so the closed trades inside a drawdown need not sum to its depth.
6. **Cross-check.** The overview's `validations` hold each validation's score only; the figures are in the sections of `get_upload_results`, when they ran. `market_regime`: `result.regimes.<axis>.<regime>.total_return_pct` and `matrix`. `trade_sequence`: `observed.longest_losing_streak` against `bands.longest_losing_streak` (`p50`, `p95`), and `observed.max_drawdown` against `bands.max_drawdown`; that drawdown is of the closed trades in their own order, so compare it with its bands and not with the headline's max drawdown. Monthly returns are in the `returns` section. The `trade_distribution` chart page of `get_upload_chart` (`visuals` false) gives the MAE against MFE scatter as text.
7. **What the findings point to.** The trades were made elsewhere: report the group and the evidence, and name the kind of change (an earlier exit, a filter on a regime, fewer trades) without a node, unless the user wants the rules rebuilt on Backtest Labs (backtesting-a-strategy). In the template the first line names the upload (file name, symbols, period), the headline has no gross return (a list's P&L is as its file states it), and the last line but one names that kind of change.

## Report template

```
Run: <strategy>, <ticker>, <interval>, <period>; <n> closed trades, <w> winners / <l> losers
Headline: return <x>% (gross <x>%), profit factor <x>, expectancy <money>, max drawdown <x>%
Exits: median MFE captured <x> (winners), <k> losers were up more than <t>% before closing down; <reading>
Entries: MAE% median winners <x> / losers <x>, 90th pct winners <x>; <reading>
Costs: chain cost <money> = <x>% of gross profit; slippage <x>% of starting equity; <n> trades within +/-<x>% of zero
Time and regime: worst months <list with P&L>; regime returns <uptrend/downtrend/vol cells>; winners held <h>h median vs losers <h>h
Sequence: longest loss streak <n> (Trade Sequence median <m>, p95 <p>); largest drawdown <x>% from <date> to <date> made by <k> chains: <top three with P&L>
Where the edge leaks: <one or two groups, with the evidence that singles them out>
Change that targets it: <node or setting, one per finding>
Not established: <what this log cannot tell>
```

Report what the rows show. No verdict on whether to trade it, no sizing advice.

## References

- `references/derivations.md`: every formula from the log's columns, with the row semantics.
- `references/diagnostics.md`: the five groups, the exact statistics for each and how to read them.
