# Diagnostics

Compute these on the closed-trade table from `derivations.md`. Winners have `realized_pnl` above 0, losers below. Report n beside every percentile.

## 1. Exits (did the trade keep what it had)

| Statistic | How | Reading |
|---|---|---|
| MFE captured, winners: median, 25th pct | `(realized_pnl + commission) / mfe_value` | a median below about 0.5 gave back half the best profit. Many at 1 left on gaps, which a target won't repeat |
| Give-back, winners: median | `MFE_pct - return_pct` | what a trailing stop could recover |
| Losers that were up | count with `mfe_value` above 0.5 x `initial_risk`, or MFE_pct above 1% without R | a target or trailing stop turns some into wins |
| Open profit lost by losers | sum of their `mfe_value` | what the strategy held and gave back |

This finds that the exit is the problem. exit-engineering sets the level.

## 2. Entries (was the trade right at the start)

| Statistic | How | Reading |
|---|---|---|
| MAE_pct, winners against losers | 50th, 75th and 90th pct | winners' 90th far below losers' median: a stop fits between them. When they overlap, the entry doesn't tell good trades from bad |
| Winners with MAE_R above 1 | share | they lost a full R first, so the entry is early |
| Immediate losers | `mfe_value` at or near 0 | never went the right way |
| Best winners' MAE | top quarter by return against the rest | deep there too: the timing is loose everywhere |

## 3. Costs (is the edge paying for itself)

| Statistic | How | Reading |
|---|---|---|
| `cost_over_edge` | total cost over P&L before costs | above about 0.3, costs take too much |
| Near-zero trades | return smaller than twice the trade's cost | trading often without an edge |
| Cost per chain against `expectancy` | average of each | when close, a small change in slippage turns it negative |
| Legs per chain | average | many small entries each pay the spread |

## 4. Time and regime (when does it lose)

| Statistic | How | Reading |
|---|---|---|
| P&L by month and year | sum by exit date | which months hold the loss |
| P&L by exit weekday | sum by weekday | usually noise on daily data |
| Holding time, winners against losers | median `holding_period_hours` | losers held much longer need Max Hold or a stop |
| Loss by holding time | group by days on daily and longer intervals (1, 2 to 5, 6 to 20, longer), by hours on intraday | hours are calendar time, so a weekend counts |
| Regime | `market_regime.total_return_pct_by_regime` | a loss in one regime suggests a filter |
| Underwater periods | sum the exits inside each one | few trades: sizing or a stop. Many: regime or trading too often |

## 5. Sequence (was it the order)

| Statistic | How | Reading |
|---|---|---|
| Longest loss streak | against `trade_sequence.longest_losing_streak` | at the p95 it was bad luck, at the median it is normal for the strategy |
| Drawdown rank | `trade_sequence.max_drawdown_percentile_rank` | low: most orders drew down less, so the order was unlucky |
| Streak P&L | the streak's loss against `max_drawdown_value` | whether the streak made the worst drawdown |

## Writing the finding

Lead with one group. Give the statistic, its value with n, what it is compared with, and what to change:

- **Exits:** a target or trailing stop (exit-engineering), or an earlier exit signal.
- **Entries:** a second condition, or `cross` instead of `state`.
- **Costs:** fewer, larger trades, or a filter that removes the near-zero ones. Changing the slippage setting is not a fix.
- **Time and regime:** a regime filter, or Max Hold for long losers.
- **Sequence:** sizing, not the signals.
