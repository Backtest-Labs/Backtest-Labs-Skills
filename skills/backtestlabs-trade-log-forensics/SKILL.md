---
name: backtestlabs-trade-log-forensics
description: Finds where a strategy loses its edge from its trade log and drawdowns, looking at exits, entries, costs, losing streaks, holding times and market conditions. Use when the user asks why a strategy lost money, what went wrong in a period, whether entries or exits are the problem, or which trades caused a drawdown, for a Backtest Labs backtest or a Trade Analyzer upload. Not for setting stop and target levels (exit-engineering) or running the validation suite (robustness-audit).
---

# Trade-log forensics on Backtest Labs

The trade log has every fill with its excursions, holding time and costs. Working it out in total shows whether the problem is entries, exits, costs, market conditions or the order of the trades. Compute everything from the rows.

## Workflow

1. **Find the run** with `list_runs`. If names repeat, take the one the user described, else the newest, and say which. Read the overview, `summary` and `drawdowns` with `get_results`. If you need R, read `portfolio.risk_anchor` with `get_strategy`.
2. **Fetch every page** of `get_trades` before computing anything. Save the pages to files and compute from those where you can.
3. **Build the closed-trade table** from the SELL and SHORT_COVER rows, with the formulas in `references/derivations.md`. `realized_pnl` already includes costs, so never subtract them again.
4. **Compute the diagnostics** in `references/diagnostics.md`: exits, entries, costs, time and regime, sequence. Show counts, sums and percentiles.
5. **Explain the drawdowns.** For each of the deepest, sum the closing fills inside it and list the largest losses. One large loss points to sizing or a stop. Many small ones point to market conditions or trading too often.
6. **Cross-check** with `market_regime`, `trade_sequence` and the `trade_distribution` charts (`visuals` false).
7. **Report** with the template below. Then use exit-engineering for exit levels, backtesting-a-strategy for a filter, or walk-forward-parameter-selection for a parameter.

## What the groups mean

| Group | The symptom in numbers | Points to |
|---|---|---|
| Exits | winners' median MFE captured below about 0.5; losers that were up first | a target, a trailing stop or an earlier exit |
| Entries | winners' MAE% close to losers' | early entries; a second condition, or `cross` instead of `state` |
| Costs | costs above about 0.3 of gross profit; many trades near zero P&L | fewer or larger trades |
| Time and regime | losses in a few months or one regime; losers held much longer than winners | a regime filter or Max Hold |
| Sequence | a losing streak at or above the Trade Sequence p95 | sizing, not the signals |

A stretch with no trades is a result, not a bug.

## An uploaded trade list

The same diagnostics work on a Trade Analyzer upload, with these differences:

1. **Context.** Find it with `list_uploads`, then read the overview (`validity` first), `trade_distribution` and `drawdowns` with `get_upload_results`. `basis` `closed_trades` means there is no price data behind the trades.
2. **The table is ready.** `get_upload_trades` gives one row per closed trade, so there are no fills to pair. Fetch every page.
3. **Formulas.** Entry cost = `quantity` × `entry_price` × the symbol's `point_value`. MAE% and MFE% are `mae` and `mfe` over that. MFE captured = `pnl` ÷ `mfe`, after costs; for before costs add `commission` back and take `swap` off, and leave `slippage` out. For the cost share use `cost_stress` when it ran (`costs_paid` ÷ `net_profit_before_costs`), else sum the cost columns and say it is unsized. Don't divide by `return_pct`, which is rounded.
4. **What it can't answer.** There is no R. Without price data, `mae` and `mfe` exist only when the file gives them, so exits and entries may have nothing to compute: say which groups you left out. A trade that opens and closes inside one bar has no excursion beyond its own result. If many do, say a shorter interval would measure them.
5. **Drawdowns.** A recovered period nets to about zero, so look at the trades from its start to its lowest point: `statistics.max_drawdown_date` for the deepest, the lowest running sum of `pnl` for the others. Compare dates by calendar day.
6. **Cross-check** with the `market_regime` and `trade_sequence` sections when they ran, and `returns` for months. Trade Sequence's drawdown is of closed trades in order, so compare it with its own bands, not the headline.
7. **What to suggest.** Name the kind of change, such as an earlier exit or a filter, not a node, unless the user wants the rules rebuilt on Backtest Labs. In the template, name the upload in the first line and leave out the gross return.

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

Report what the rows show. Give no verdict on whether to trade it and no sizing advice.

## References

- `references/derivations.md`: the formulas, and what each kind of row holds.
- `references/diagnostics.md`: the statistics for each group and how to read them.
