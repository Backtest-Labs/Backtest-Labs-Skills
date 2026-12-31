---
name: backtestlabs-walk-forward-parameter-selection
description: Chooses parameter values for a Backtest Labs strategy with one Walk Forward and Parameter Sensitivity backtest instead of one backtest per value. Use when the user asks which period, threshold or level is best, wants to optimize or tune a strategy, or asks how stable a parameter is. Not for the full validation suite (robustness-audit) or for stop and target levels from the trades (exit-engineering).
---

# Walk-forward parameter selection on Backtest Labs

Testing values one at a time finds the one that fit the past. Walk Forward picks values on one window and scores them on the next. Parameter Sensitivity scores the values around each one. Together they show whether a range of values works, and where its middle is.

## Two entry points

If a completed backtest already has both sections, start at step 5 and offer the update instead of making it. To find one, look for `walk_forward` and `parameter_sensitivity` under `sections` in `get_results`. The newest run may not have them, and an audit copy usually does. Say which run you used. Otherwise start at step 1.

## Workflow

1. **Account and strategy.** Check with `get_account` that the plan includes both validations and what runtime or balance is left. Read the document with `get_strategy`.
2. **Find the parameters** in the nodes' `tunable_keys` (`get_document_reference`). Pick one or two: the ones the user asked about, else the entry indicator's period or threshold.
3. **Set the sweep** with `references/sweep-format.md`. Tell the user how many backtests it means: the steps multiplied together, times the windows.
   - Walk Forward: `mode` rolling, `numRuns` 10, `oosPercent` 20 to 30, up to 5 `steps`, and the `objective` the user cares about.
   - Parameter Sensitivity: the same parameters with `parameterScope` `selected`, `variationPercent` 25, `variationsPerParam` 6, `surfaceGridSize` 5, `surfaceAxes` manual for two parameters or auto for one, and a matching `rankMetric`.
   - `holdOut` on.
4. **Save and run.** Save a copy with `create_strategy` as `<name> sweep`, or use `update_strategy` when the user prefers. Call `run_backtest` with `check_only` true: neither validation may be listed as not running. Tell the user the price on Pay-Per-Run, then start it and call `get_run_status` with `wait_seconds` 60 until it ends.
5. **Read the range** with `references/plateau-reading.md`. A plateau is a run of neighboring values that all score close to the best. Take its center, not the single best value. Judge stability from the values the windows chose, with `jumpy` beside them.
6. **Decide once.** Take the plateau's center when it agrees with the windows' choices. When they disagree, the windows win, because they were scored out of sample.
6a. **When the two measure different things.** If the objective and the ranking metric differ, say so and don't compare their numbers. If Walk Forward never tried the center value, say its evidence is for the nearest value it tried.
7. **Update and confirm.** Save the chosen values with `update_strategy`, with Walk Forward and Sensitivity off and `holdOut` on, and run it. Compare its hold-out with the baseline's.
8. **Report** with the template below. If the user wants another round, say that each one adds trials the overfitting figures don't count.

## Report template

```
Strategy: <name>; parameters swept: <node type>.<key> <min>..<max> in <steps>, <...>
Sweep run: <windows> windows, <oos>% OOS, objective <name>; <combinations> combinations
Walk forward: WFE <x>% (100% = out-of-sample earned at the in-sample yearly rate); stitched OOS <x>% vs buy and hold <x>%; <k>/<n> OOS windows profitable
  chosen per window: <values in order>; stability: spread <x>, largest step <x>, jumpy <yes|no>
Sensitivity (<metric>): baseline <x> at <value>; points: <value: metric> ...; plateau <from>..<to> (within <band> of best <x> at <peak>)
Decision: <key> = <value> (plateau centre; windows chose <modal value> in <m> of <n>; <centre also the peak | centre not tried by walk forward | objective and metric differ>, as applies)
Confirmation run: hold-out Sharpe IS <x> / OOS <x> (baseline <x> / <x>); max DD OOS <x> (baseline <x>); OOS trades <n>
How to read it: <two sentences: what the region shows and what one confirmation cannot>
```

Report what the sweep shows. Give no verdict on whether to trade it and no sizing advice.

## References

- `references/sweep-format.md`: the settings of both validations, their rules and the problems a sweep can raise.
- `references/plateau-reading.md`: how to turn the windows, points and surface into one value.
