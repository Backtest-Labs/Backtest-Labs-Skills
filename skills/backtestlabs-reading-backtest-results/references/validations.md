# Validations

Each one has a block in the overview and a full section of the same name. `score` has a `state` (pass, warning, fail or info), a `total` from 0 to 100 and `low_confidence` when there are too few trades. The section adds the `parts` and `checks` behind it. Quote it as the app's score.

## Monte Carlo (`monte_carlo`)

Draws the closed trades at random, with repeats, into many equity paths. It shows how wide the outcomes could have been.

- **Read:** `actual_final_equity` against the median and the confidence range, `final_equity_percentile_rank` (50 is typical), `max_drawdown_p5_pct` (5% of paths went deeper), `probability_of_profit_pct`, `risk_of_ruin_pct` (paths that lost half the capital).
- **Trap:** it only knows this run's trades, and few trades give a wide range. Its "actual" figures see closed trades only, so compare them with the simulated ones, not the summary.

## Trade Sequence (`trade_sequence`)

Shuffles the order of the same trades. It shows how much of the drawdown and the losing streak was luck of the order.

- **Read:** `max_drawdown_percentile_rank` (higher is milder than most orders), `longest_losing_streak` and `longest_time_underwater` against their median and p95, `risk_of_ruin_pct`.
- **Trap:** a high drawdown rank was a lucky order, so expect worse. It also sees closed trades only.

## Hold-Out (`hold_out`)

Backtests an earlier part and a later part separately. It shows whether the strategy kept working.

- **Read:** `split_date`, the in-sample and out-of-sample Sharpe, CAGR, max drawdown and win rate, `cagr_change_pp`, and the closed trades in each part.
- **Trap:** a better second half can be an easier market, so compare `buy_hold_cagr_pct`. Each part starts flat, so a trade open on `split_date` is cut, and the parts don't add up to the whole.

## Market Regime (`market_regime`)

Sorts every bar by trend and by volatility. It shows whether the strategy works in all conditions or one.

- **Read:** `total_return_pct_by_regime` and `total_return_spread_pp`. With a benchmark, read the full section, which has the benchmark in the same regimes.
- **Trap:** a long-only strategy that loses in downtrends may only be following the market. Ask whether it lost less than buy and hold. A regime under 20 bars is left out.

## Rolling Window (`rolling_window`)

Backtests 3 to 12 windows in a row. It shows whether the result is spread out or came from one stretch.

- **Read:** `profitable_windows` of `total_windows`, `windows_beating_buy_and_hold`, `worst_excess_return` with its dates, `trend`, `windows_under_trade_floor`.
- **Trap:** rolling windows overlap, so one good stretch lifts several. Non-overlapping is stricter.

## Cost Stress (`cost_stress`)

Repeats the backtest with costs from 1x to 3x. It shows how much more cost the profit can take.

- **Read:** `breakeven_cost_multiplier` (null when still profitable at 3x or already losing at 1x), `net_profit_at_2x` and `net_profit_at_3x`, `profit_change_per_1x_cost_pct`.
- **Trap:** still profitable at 3x can be a thin margin. A change of -25 means each step takes a quarter of the profit.

## Execution Robustness (`execution_robustness`)

Repeats the backtest with fills one to three bars late. It shows whether the strategy depends on fast fills.

- **Read:** `baseline_sharpe` against `avg_delayed_sharpe` and `worst_sharpe`, `significance`, and whether late entries or late exits cost more.
- **Trap:** one bar is a large part of a short trade. Read it against `avg_hold_bars`.

## Parameter Sensitivity (`parameter_sensitivity`)

Moves each parameter alone above and below its value. It shows whether nearby values work too.

- **Read:** `baseline_metric`, `median_metric`, `worst_metric`, `most_sensitive_parameter` with `max_adverse_change`, `variations_completed`.
- **Trap:** it misses how parameters interact. A variation above 25% is a stress test, not a look at nearby values.

## Walk Forward (`walk_forward`)

Picks the best values on one window, applies them to the next, and joins the results. It shows whether re-tuning would have kept working.

- **Read:** `walk_forward_efficiency_pct` (50 is the common passing line; above 100 is luck or a trend), `stitched_oos` against `buy_and_hold_total_return_pct`, `oos_profitable_windows`, `parameters_jumpy`.
- **Trap:** when the joined result trails buy and hold, re-tuning isn't earning its keep, whatever the efficiency.

## Overfitting (`overfitting`)

Runs many variants with every parameter changed together. It shows whether the result is an edge or the best of many tries.

- **Read:** `pbo_pct` (at 50 or above, picking the best variant was no better than a coin flip), `deflated_sharpe_ratio_pct` (above 95 the Sharpe is unlikely to be chance; below 50 chance alone would explain it), `probability_oos_loss_pct`, `min_track_record_met`.
- **Trap:** it only counts this pool. Every change the user makes afterwards is another try it doesn't know about.
