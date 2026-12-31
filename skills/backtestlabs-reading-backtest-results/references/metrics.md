# Metrics

Values from the `get_results` overview and `summary` section. `_pct` is percent and `_pp` is percentage points.

## Returns

| Value | Shows | How to read | Trap |
|---|---|---|---|
| `total_return_pct` | return over the period | beside the benchmark's and `gross_return_pct` | with 40% average exposure, most of the account sat idle |
| `cagr_pct` | yearly growth rate | | a period under a year is scaled up to one |
| `gross_return_pct` | return before costs | gross minus net is `cost_drag_pp` | high gross and low net is a cost problem |
| `cost_drag_pp` | what costs took from the return | split into commission, slippage, borrow and interest | volume-based slippage grows with order size |
| `final_equity`, `final_cash` | at the last bar | equity includes an open position | |
| `excess_return_pp` (per benchmark) | return minus the benchmark's | answers "did it beat buy and hold" | a benchmark that started late covers less time |
| `dividends.impact_on_return_pp` | dividends' share of the return | | stocks only |

## Risk

| Value | Shows | How to read | Trap |
|---|---|---|---|
| `annualized_volatility_pct` | how much returns vary | beside the benchmark's | |
| `sharpe_ratio` | return over the risk-free rate, per unit of volatility | with `data_sufficiency.data_points` | many bars don't mean many trades: check SQN |
| `sortino_ratio` | the same, counting only downside | above Sharpe when losses are small and gains uneven | |
| `calmar_ratio` | CAGR over max drawdown | | null without a drawdown |
| `max_drawdown_pct` | deepest fall from a peak | with `longest_drawdown_days` | `max_drawdown_value` can be on another bar |
| `drawdown_at_end_pct` | drawdown at the last bar | above 0: the run ended underwater | |
| `avg_drawdown_pct` | average depth while below a peak | | |
| `p95_drawdown_pct`, `tail_average_drawdown_pct` | where the worst 5% of bars start, and their average | the bad stretches, where the max is one bar | |
| `time_underwater_pct` | share of bars below a peak | with the depth | high for most strategies |
| `ulcer_index` | depth and length of drawdowns in one figure | lower is smoother | |
| `recovery_factor` | net profit over the max drawdown in money | how many times the worst loss was earned back | |
| `best_day_pct`, `worst_day_pct`, `worst_month_pct` | the extremes | | weekly and monthly runs use the bar |
| `positive_days_pct` | share of days with a gain | with `average_leverage` | days out of the market count as not positive |
| `tail_ratio` | best 5% of bars against the worst 5% | above 1: the good tail is longer | |
| `skewness` | which side the rare large moves are on | positive: gains; negative: losses | |
| `excess_kurtosis` | how extreme the tails are | 0 is a normal distribution | one bar can set it |
| `average_leverage`, `max_leverage` | how much of the equity is invested | 1.0 is all of it, above 1 is borrowed | an average, not time in the market |
| `margin_calls` | falls below the call level | any above 0 is a sizing problem | |

## Trades

`closed_trades` counts every sell and cover, so a position closed in parts counts more than once. `fills` counts every execution.

| Value | Shows | How to read | Trap |
|---|---|---|---|
| `win_rate_pct` | share of trades that made money | with `payoff_ratio` | a high rate can still lose |
| `profit_factor` | gross profit over gross loss | above 1 makes money | null when no trade lost |
| `payoff_ratio` | average win over average loss | with the win rate | |
| `expectancy` | average P&L per trade | its sign is the strategy's edge | small against costs is fragile |
| `average_win`, `average_loss`, `largest_win`, `largest_loss` | trade sizes | `largest_win` against `total_pnl` | one trade can hold most of the profit |
| `pnl_std`, `sqn` | spread of trade P&L, and System Quality Number | below about 1.6 the average trade isn't distinguishable from zero | null under 30 trades. The count stops at 100: past that, multiply by sqrt(n / 100) for the t-statistic |
| `max_win_streak`, `max_loss_streak` | longest runs | Trade Sequence gives the odds | |
| `annual_turnover_pct` | how often the account turns over | 2400% is 24 times a year | |
| `total_commissions`, `total_slippage`, `total_borrow_cost`, `total_margin_interest` | costs paid | against `total_pnl` | |

## Data sufficiency

`data_points` is the number of bar returns behind the annualized figures. Quote it on a run of days or weeks.

## Trade analysis section

`holding_period_hours` runs from the first entry to the final exit. `capacity` is order size against the ticker's normal volume. A `p95_pct` above a few percent means real orders would move the market more than the backtest assumes.
