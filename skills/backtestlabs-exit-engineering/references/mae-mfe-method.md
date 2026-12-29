# MAE and MFE method

From each closing fill (SELL or SHORT_COVER row of `get_trades`):

```
entry_cost = quantity * price - realized_pnl - commission     (the fill's own row; price is the exit fill)
return_pct = realized_pnl / entry_cost * 100                  (pnl_pct in the row is this rounded to two decimals)
MAE_pct    = |mae_value| / entry_cost * 100                   (mae_value is stored negative; 0 when the trade never went against)
MFE_pct    = mfe_value / entry_cost * 100
outcome    = winner if realized_pnl > 0, loser if < 0
```

For a short cover, entry_cost = quantity * price + realized_pnl + commission. Never divide `realized_pnl` by `pnl_pct`: the rounding puts trades several percent off and a breakeven trade divides by zero.

MAE and MFE are measured in money against the weighted average entry of the units closed, from every held bar's high and low with the exit fill as the last point, so the realized move always lies inside the excursion: an exit on a favorable gap at the open sets MFE to the exit itself, and an adverse gap sets MAE. A chain with several entry legs has one excursion pair per closing fill.

## Percentiles

Sort each group's values; the p-th percentile is the value at rank ceil(p/100 x n). Report with n.

| Group | 50 | 75 | 90 | max | n |
|---|---|---|---|---|---|
| winners MAE% | | | | | |
| losers MAE% | | | | | |
| winners MFE% | | | | | |
| losers MFE% | | | | | |
| winners give-back (MFE% - pnl%) | | | | | |

The gap to look for: winners' 90th percentile MAE% below losers' 50th. A stop between them cuts over half the losers early and touches a tenth of the winners. When the two overlap, no stop separates them and the finding belongs to entries.

## Estimating a stop at s%

For each closed trade:

```
new_pnl_pct = -s            if MAE_pct > s
            = pnl_pct       otherwise
new_pnl     = new_pnl_pct / 100 * entry_cost
```

Sum `new_pnl - realized_pnl` over all trades. Count winners with MAE_pct > s (winners lost) and losers with MAE_pct > s (losers cut). The stop fill replaces the signal exit, so no extra slippage is charged unless the strategy re-enters after the stop.

Fragility checks on the same numbers:

```
top3_share   = sum of the three largest (new_pnl - realized_pnl) / total change
half_split   = the change summed over the first half of the trades in time, and over the second
pct_change   = sum(new_pnl_pct - return_pct) over the changed trades   (position size out of the picture)
```

A top-three share near 1, or a split where one half loses, means the level fits this sample. Report them with the estimate.

The estimate works from the log's MAE, the worst intraday low. The Stop Loss node fires on a close below the level and fills at the next open, so some trades counted as stopped would not have been (low below, close above), and every stopped loss is the level plus the overnight gap. Read the estimate as the most trades a stop could touch and the least it would lose per stop.

## Estimating a target at t%

```
new_pnl_pct = +t            if MFE_pct >= t
            = pnl_pct       otherwise
```

Count losers with MFE_pct >= t (losers turned) and winners with pnl_pct > t (winners capped, their excess `pnl_pct - t` forgone).

## Estimating a trailing stop at d%

```
new_pnl_pct = MFE_pct - d   if MFE_pct > d and (MFE_pct - d) > pnl_pct
            = pnl_pct       otherwise
```

This is an upper bound, not an estimate like the other two: it assumes the best price came before any pull-back of d, and it leaves untouched the trades that a trailing level would have stopped before they reached their best. The log holds each trade's extremes, not its path, so the order of the high and the low is unknown. Quote it as "at most", and let the run set the number.
