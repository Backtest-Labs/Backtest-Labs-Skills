# Scorecard rubric

What each test can hide, and what it leaves open.

| Test | Trap | Leaves open |
|---|---|---|
| Sample | Under about 30 closed trades, every trade-based test describes a handful of outcomes. | Everything. |
| Hold-Out | It is one split, and the later half is one market. | Whether the later half was an easier market. Compare its buy-and-hold CAGR. |
| Rolling Window | Rolling windows overlap, so one good stretch lifts several. | Why the worst window lost. |
| Walk Forward | An efficiency above 100% is luck or a trend, not strength. | Which value to use (walk-forward-parameter-selection). |
| Parameter Sensitivity | One parameter at a time, so it misses interactions. A null `most_sensitive_parameter` means every tested value did at least as well as the set one. | Whether the set value is on a plateau or a peak. |
| Overfitting | It only counts this pool, not other changes the user has tried. | Path risk and costs. |
| Monte Carlo | It reuses the run's own trades, so it can't produce a worse one. | Whether those trades are typical. |
| Trade Sequence | A high drawdown rank means a lucky order. Plan for `max_drawdown_p5_pct`. | Sizing. |
| Cost Stress | Still profitable at 3x with a steep `profit_change_per_1x_cost_pct` is a thin margin. | Whether the base costs fit the user's market. |
| Execution Robustness | The delay is in bars, so read it against `avg_hold_bars`. | How late the user's own orders are. |
| Market Regime | A long-only strategy that loses in downtrends may only be following the market. Compare the benchmark in the same regime. | Whether a filter would have kept the gains. |

## Cross-reads

| Pair | What the combination says |
|---|---|
| Hold-Out fine, PBO high | The strategy held up, but so would many nearby settings. The numbers chosen aren't special. |
| WFE passing, `parameters_jumpy` true | Re-tuning worked, but no single value stands out. |
| Cost Stress profitable at 3x, delayed Sharpe far lower, short holds | The profit is in the first bar after the signal. Late fills are the risk, not fees. |
| Monte Carlo rank near 50, Trade Sequence drawdown rank high | A typical outcome with a lucky order. Plan for `max_drawdown_p5_pct`. |
| Rolling `trend` weakening, later Walk Forward windows losing | The edge is fading. |
| Large regime spread, low rolling consistency | It works in one kind of market. |
| Sensitivity's worst far below baseline, DSR high | The Sharpe is unlikely to be chance, but a nearby setting breaks it. |
