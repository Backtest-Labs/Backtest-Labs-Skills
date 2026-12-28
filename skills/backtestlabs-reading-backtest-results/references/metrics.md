# Metrics

Values from `get_results`, overview and `summary` section. Names ending `_pct` are percent, `_pp` percentage points, money in the run's quote currency. A null comes with a note under `notes`.

## Returns

| Value | Shows | How to read | Trap |
|---|---|---|---|
| `total_return_pct` | compounded return over the period | against the benchmark's and against `gross_return_pct` | on 40% average exposure it is a return on a partly idle account |
| `cagr_pct` | compound annual growth rate | the per-year rate the period's return implies | on a period under a year it scales a part of a year to a whole one |
| `gross_return_pct` | return with every cost added back | gross minus net is `cost_drag_pp` | a strategy whose gross is high and net low is a cost problem, not a signal problem |
| `cost_drag_pp` | commission, slippage, borrow and interest as points of return | with `commission_drag_pct`, `slippage_drag_pct`, `borrow_drag_pct`, `interest_drag_pct` (each a share of starting equity) | slippage under `volume_based` grows with fill size against bar volume |
| `final_equity`, `final_cash` | equity and cash at the last bar | equity includes an open position | |
| `excess_return_pp` (per benchmark) | ticker return minus the benchmark's | the number the "beat buy and hold" question wants | a late-starting benchmark covers a shorter period (`warnings`) |
| `dividends.impact_on_return_pp` | dividends' share of the return | `received`, `reinvested` (DRIP), `in_lieu_paid` on shorts | stocks only |

## Risk

| Value | Shows | How to read | Trap |
|---|---|---|---|
| `annualized_volatility_pct` | standard deviation of bar returns, annualized | against the benchmark's | intraday runs annualize by bars per day times the base |
| `sharpe_ratio` | annualized Sharpe, net of the risk-free rate | with `data_sufficiency.data_points`, the bar returns it is computed from | null with a note when the equity never changes; many bars behind a Sharpe say nothing about whether a few trades decided the result, which is SQN's question |
| `sortino_ratio` | annualized return over the risk-free rate per unit of downside deviation, the shortfalls below the risk-free rate | above Sharpe when losses are small and gains lumpy | |
| `calmar_ratio` | CAGR over max drawdown | a return-per-unit-of-pain figure | null without a drawdown |
| `max_drawdown_pct` | deepest fall from a running peak | with `longest_drawdown_days` and `max_drawdown_date` | `max_drawdown_value` (money) can be on another bar |
| `drawdown_at_end_pct` | drawdown at the last bar | above 0 means the run ended underwater | |
| `avg_drawdown_pct` | mean drawdown over the bars spent below a peak | how deep the run sat while underwater, on average | |
| `p95_drawdown_pct`, `tail_average_drawdown_pct` | the depth the deepest 5% of all bars reach, and their mean | against the max: the max is one bar, these are the bad stretch | every bar counts, one at a peak as 0 |
| `time_underwater_pct` | share of all bars below the running peak | how much of the run was spent waiting to recover | most strategies sit underwater most of the time; read it with the depth |
| `ulcer_index` | root mean square of the drawdown over all bars, in percent | depth and length of the drawdowns in one figure; lower is smoother | |
| `recovery_factor` | net profit over the max drawdown in money | how many times the worst loss was earned back | |
| `best_day_pct`, `worst_day_pct`, `worst_month_pct` | the extremes | with `positive_days_pct` | weekly and monthly runs report the best and worst bar |
| `positive_days_pct` | share of days whose return is above zero | read with `average_leverage`: a flat day out of the market counts as not positive | a strategy invested 40% of the time cannot score far above 40%; the figure describes exposure as much as hit rate |
| `tail_ratio` | 95th percentile bar return over the magnitude of the 5th | above 1: the good tail is longer | |
| `skewness` | skewness of bar returns | positive: rare large gains; negative: rare large losses | |
| `excess_kurtosis` | how heavy the tails of the bar returns are | 0 is a normal distribution; above it, more extreme returns than one has | one extreme bar can set it |
| `average_leverage`, `max_leverage` | gross exposure over equity | 1.0 is fully invested; above 1 means borrowing | mean exposure, not time in market |
| `margin_calls` | times a position fell below the call level | any value above 0 with margin on is a sizing problem | |

## Trades

`closed_trades` counts closing fills (SELL or SHORT_COVER rows); a position exited in parts counts once per exit. `fills` counts every execution.

| Value | Shows | How to read | Trap |
|---|---|---|---|
| `win_rate_pct` | share of closed trades that made money | with `payoff_ratio` | high win rate with payoff below 1 can lose |
| `profit_factor` | `gross_profit` over `gross_loss` | above 1 is net positive; 1.5 to 2 is typical of a working edge | capped at 999.99; null with note when no trade lost |
| `payoff_ratio` | mean win over mean loss, as magnitudes | with win rate: expectancy = win rate x mean win minus loss rate x mean loss | |
| `expectancy` | average P&L per closed trade | the sign of the edge in money | small against costs per trade means fragile |
| `average_win`, `average_loss`, `largest_win`, `largest_loss` | the trade P&L shape | `largest_win` against `total_pnl` | one trade holding most of the P&L |
| `pnl_std`, `sqn` | dispersion; System Quality Number = sqrt(n) x mean P&L / std, n counted up to 100, null under 30 closed trades | up to 100 closed trades SQN is the t-statistic of the average closed trade against zero, so it is the fastest check of whether the trade sample supports the expectancy: below about 1.6 the average trade is not distinguishable from zero; 2 and above is | past 100 closed trades more trades no longer raise it: multiply it by sqrt(n / 100) for the t-statistic |
| `max_win_streak`, `max_loss_streak` | longest runs | Trade Sequence gives the odds of the loss streak | |
| `annual_turnover_pct` | SEC turnover, annualized | 2400% means the account turned over 24 times a year | |
| `total_commissions`, `total_slippage`, `total_borrow_cost`, `total_margin_interest` | costs paid | against `total_pnl` | |

## Data sufficiency

`data_sufficiency` in the summary section: `data_points` (the bar returns the annualized statistics are computed from) and `bars_per_year` (what they are annualized by). On a run of a few days or weeks, quote the number of bar returns beside them.

## Trade analysis section

`holding_period_hours` (mean, median, min, max; first entry to final exit) and `capacity` (`basis` `adv_shares` for stocks: shares over the mean daily volume of the prior 20 sessions; `volume_24h_notional` for crypto: value over the value traded in the 24 hours before the fill's bar; `median_pct`, `p95_pct`, `max_pct`). A p95 above a few percent of daily volume means the backtest's fills would move a real market more than the slippage model assumes.
