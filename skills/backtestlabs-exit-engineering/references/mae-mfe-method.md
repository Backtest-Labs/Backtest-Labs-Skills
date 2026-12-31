# MAE and MFE method

For each closing fill (SELL or SHORT_COVER row of `get_trades`):

```
entry_cost = quantity * price - realized_pnl - commission     (long)
           = quantity * price + realized_pnl + commission     (short cover)
return_pct = realized_pnl / entry_cost * 100
MAE_pct    = |mae_value| / entry_cost * 100
MFE_pct    = mfe_value / entry_cost * 100
outcome    = winner if realized_pnl > 0, loser if < 0
```

Don't get the entry cost from `pnl_pct`: it is rounded, and zero on a breakeven trade.

MAE and MFE run from the entry to the exit fill, against the average entry of the units closed. The exit fill counts, so a trade that left on a gap has its extreme at the exit.

## Percentiles

Sort each group. The p-th percentile is the value at rank ceil(p/100 x n).

| Group | 50 | 75 | 90 | max | n |
|---|---|---|---|---|---|
| winners MAE% | | | | | |
| losers MAE% | | | | | |
| winners MFE% | | | | | |
| losers MFE% | | | | | |
| winners give-back (MFE% - return%) | | | | | |

Look for the winners' 90th percentile MAE% below the losers' 50th. A stop between them cuts over half the losers and a tenth of the winners. If they overlap, no stop separates them and the problem is the entries.

## Estimating a stop at s%

```
new_pnl_pct = -s            if MAE_pct > s
            = return_pct    otherwise
new_pnl     = new_pnl_pct / 100 * entry_cost
```

Sum `new_pnl - realized_pnl`, and count the winners lost and the losers cut. Then check that the gain isn't an accident of this sample:

```
top3_share   = sum of the three largest (new_pnl - realized_pnl) / total change
half_split   = the change over the first half of the trades, and over the second
pct_change   = sum(new_pnl_pct - return_pct) over the changed trades
```

A top-three share near 1, or a half that loses, means the level fits this sample. Report the checks with the estimate.

MAE uses the bar's low, while the node needs a close past the level and fills at the next open. So the estimate is the most trades a stop could touch and the least each would lose.

## Estimating a target at t%

```
new_pnl_pct = +t            if MFE_pct >= t
            = return_pct    otherwise
```

Count the losers turned into wins, and the winners capped with what they gave up.

## Estimating a trailing stop at d%

```
new_pnl_pct = MFE_pct - d   if MFE_pct > d and (MFE_pct - d) > return_pct
            = return_pct    otherwise
```

Quote this as "at most". The log has each trade's best and worst price but not which came first, so trades a trailing stop would have closed early are counted as untouched.
