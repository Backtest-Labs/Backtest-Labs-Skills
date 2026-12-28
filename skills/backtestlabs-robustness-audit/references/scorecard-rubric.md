# Scorecard rubric

For each validation: the fields to quote, the trap, and what it leaves open. Fields are from the `get_results` overview block; the full section is named where it adds rows. Every validation's block also carries `score`: `state`, `total` and `low_confidence`, or a `reason` when it cannot be scored. Its section adds the weighted `parts`, the `checks` a pass also needs and the fail and pass `lines`. Quote it as the app's score.

## Sample

`closed_trades` and each validation's `score.low_confidence`. Below about 30 closed trades, the trade-based tests (Monte Carlo, Trade Sequence, the per-trade parts of Hold-Out) describe a handful of outcomes. `data_sufficiency.data_points` in the summary section is the number of bar returns behind the annualized statistics. Leaves open: nothing can be concluded from a thin sample; the honest row is the count.

## Hold-Out

Quote `split_date`, `sharpe_ratio` and `max_drawdown_pct` in-sample against out-of-sample, `cagr_change_pp`, `closed_trades` per half, `buy_hold_cagr_pct` per half. Trap: one split; the out-of-sample half is also one period's market. Leaves open: whether the later half was a friendlier market (compare with its buy-and-hold CAGR) and whether the result repeats across more splits (Rolling Window, Walk Forward).

## Rolling Window

Quote `profitable_windows`/`total_windows`, `windows_beating_buy_and_hold`, `average_excess_return_pp`, `worst_excess_return` with dates, `window_return_std_pct`, `trend`, `windows_under_trade_floor`, `mode`. Trap: rolling windows overlap. Leaves open: why the worst window lost (Market Regime, trade-log-forensics on that span).

## Walk Forward

Quote `walk_forward_efficiency_pct` (50% is the common passing line), `stitched_oos` against `buy_and_hold_total_return_pct` on the same bars, `oos_profitable_windows`/`oos_total_windows`, `parameters_jumpy`. The section's `param_stability` rows (values chosen per window, `spread`, `max_step`, `jumpy`) say whether the optimizer kept choosing the same region. Trap: a WFE above 100% means out-of-sample beat in-sample, which is luck or a trend the optimizer could not see, not strength. Leaves open: the parameter value to use (walk-forward-parameter-selection reads the same section).

## Parameter Sensitivity

Quote `metric`, `baseline_metric`, `median_metric`, `best_metric`, `worst_metric`, `most_sensitive_parameter` with `max_adverse_change`, `variations_completed`/`_requested`/`_failed`. The service ranks parameters by the largest drop any single change produced, in the metric's units. Trap: one-at-a-time; interactions are Overfitting's and Walk Forward's business. A `most_sensitive_parameter` of null with the note that nothing scored below baseline means the set values are a local minimum of the metric, which is its own warning. Leaves open: whether the set value sits on a plateau or a peak (the section's per-parameter points and surface cells).

## Overfitting

Quote `pbo_pct` (at 50 and above, picking the in-sample winner was no better than a coin flip), `probability_oos_loss_pct`, `deflated_sharpe_ratio_pct` (above 95 the Sharpe stands after the deflation; below 50 a pool this size is expected to produce a Sharpe this high by chance), `probabilistic_sharpe_ratio_pct`, `baseline_sharpe_annualized` against `expected_max_sharpe_annualized`, `degradation_slope`, `trials_executed`, `min_track_record_met`, `min_backtest_length_met`. Trap: the benchmark is this pool only; every change the user makes after reading it is a trial the number does not count. Leaves open: nothing about path risk or costs.

## Monte Carlo

Quote `final_equity_percentile_rank`, the CI bounds, `actual_max_drawdown_pct` against `median_max_drawdown_pct` and `max_drawdown_p5_pct`, `probability_of_profit_pct` and `risk_of_ruin_pct`. Trap: resampling the run's own trades; it cannot produce a loss the strategy never took. Leaves open: whether the trades themselves are representative (the time-based tests).

## Trade Sequence

Quote `max_drawdown_percentile_rank`, `longest_losing_streak` and `longest_time_underwater` (actual, median, p95, rank), `risk_of_ruin_pct`. Trap: same trades, different order; an actual drawdown at a high rank (higher = milder) means a kind order, and `max_drawdown_p5_pct`, the depth 5% of the orderings went beyond, is the plan-for number. Leaves open: sizing, which is the user's.

## Cost Stress

Quote `breakeven_cost_multiplier` (or its note), `net_profit_at_2x` and `_3x` against `baseline_net_profit`, `profit_change_per_1x_cost_pct`. Trap: a profit still positive at 3x with a steep `profit_change_per_1x_cost_pct` is survival on a shrinking margin. Leaves open: whether the base costs are realistic for the user's venue (the trade analysis section's capacity figures).

## Execution Robustness

Quote `baseline_sharpe`, `avg_delayed_sharpe`, `worst_sharpe` with `worst_run_label`, `significance` and its p-value; `entries_late_avg_sharpe`, `exits_late_avg_sharpe` and `whole_trade_late_avg_sharpe` show whether late entries or late exits cost more. Trap: the delay is in bars; read it against the holding time (the section's `avg_hold_bars`). A strategy holding two bars with a one-bar delay has lost half its trade. Leaves open: whether the user's own execution is one bar late or two.

## Market Regime

Quote `total_return_pct_by_regime` for the five regimes and `total_return_spread_pp` per axis; the section adds per-cell Sharpe, closed-trade win rates and the benchmarks in the same buckets. Trap: a long-only strategy losing in the downtrend regime is the market; the question is the benchmark's loss in the same cell. Leaves open: whether a gate on the losing regime would have kept the gains (build the gated variant, one change).

## Cross-reads

| Pair | What the combination says |
|---|---|
| Hold-Out fine, PBO high | The set values held in the later half, but so would many neighbours; the result is a region, not these numbers. Read Sensitivity's plateau. |
| WFE passing, `parameters_jumpy` true | Re-optimizing worked by chasing; the user cannot pick one value from it. Walk-forward-parameter-selection or a wider plateau. |
| Cost Stress profitable at 3x, Execution delayed Sharpe far below baseline, short holds | The profit is in the first bar after the signal; costs do not kill it but a late fill does. Execution is the risk, not fees. |
| Monte Carlo rank near 50, Trade Sequence drawdown rank high | The outcome is typical of its trades; the drawdown was a kind order. Plan for `max_drawdown_p5_pct`. |
| Rolling `trend` weakening, Walk Forward later windows losing | The edge is fading through the period, in both tests. Regime timeline shows where. |
| Regime spread large, Rolling consistency low | The strategy works in one condition and the windows without it lose. A gate is the test, not a verdict. |
| Sensitivity worst far below baseline, Overfitting DSR high | The Sharpe stands after the deflation but a nearby setting breaks it; the pool was built around these values. |
