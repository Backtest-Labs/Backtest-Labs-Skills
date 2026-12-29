# Scorecard rubric

Per test, the trap and what it leaves open. The scorecard names the numbers to report; the `units` in each answer define them.

| Test | Trap | Leaves open |
|---|---|---|
| Sample | Below about 30 closed trades the trade-based tests describe a handful of outcomes. | Everything: nothing can be concluded from a thin sample. |
| Hold-Out | One split; the out-of-sample half is also one period's market. | Whether the later half was a friendlier market (compare its buy-and-hold CAGR), and whether the result repeats across more splits. |
| Rolling Window | Rolling windows overlap, so one good stretch lifts several. | Why the worst window lost (Market Regime, trade-log-forensics on that span). |
| Walk Forward | An efficiency above 100% is luck or a trend the optimizer could not see, not strength. | The parameter value to use (walk-forward-parameter-selection). |
| Parameter Sensitivity | One parameter at a time, so no interactions. A null `most_sensitive_parameter` means no tested value scored below the set one: the set values are a local minimum, which is its own warning. | Whether the set value sits on a plateau or a peak (the section's points and surface). |
| Overfitting | The benchmark is this pool only; every change made after reading it is a trial it does not count. | Path risk and costs. |
| Monte Carlo | It resamples the run's own trades, so it cannot produce a loss the strategy never took. | Whether the trades are representative (the time-based tests). |
| Trade Sequence | A high drawdown rank means a kind order; `max_drawdown_p5_pct` is the figure to plan for. | Sizing, which is the user's. |
| Cost Stress | Still profitable at 3x with a steep `profit_change_per_1x_cost_pct` is survival on a shrinking margin. | Whether the base costs are realistic for the user's venue (the capacity figures). |
| Execution Robustness | The delay is in bars: read it against `avg_hold_bars`. | Whether the user's own execution is one bar late or two. |
| Market Regime | A long-only strategy losing in downtrends is the market; compare the benchmark's loss in the same regime. | Whether a gate on the losing regime would have kept the gains. |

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
