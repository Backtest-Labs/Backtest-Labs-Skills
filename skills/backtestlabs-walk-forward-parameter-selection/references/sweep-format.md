# Sweep format

Both validations name a parameter by the node's `id` (`node_id`) and a key from its `tunable_keys` (`param`). A list item is `periods[0]`.

## Walk Forward

- `selectedParams`: one or two entries with `node_id`, `param`, `min`, `max` and `steps`. Without one it doesn't run.
- `min` and `max` stay inside the tunable range. `steps` is 1 to 5 values from min to max.
- Every value tried must keep the node's own rules, such as a fast period below the slow one.
- `mode`: `rolling` with `numRuns` 10 to 25, or `anchored` with 10 to 12. `oosPercent` is 10 to 40.
- `objective`: `car_mdd` (CAGR over max drawdown), `sharpe`, `profit_factor` or `cagr`.
- Backtests: the steps multiplied together, times `numRuns`, plus the out-of-sample runs.

## Parameter Sensitivity

- `parameterScope`: `selected` varies the entries in `selectedParams` (`node_id` and `param`). `all` varies every parameter and needs that list empty.
- `variationPercent`: 5 to 50, how far each parameter moves above and below its value. Above 25 is a stress test.
- `variationsPerParam`: 2, 4 or 6.
- `surfaceAxes`: `mode` `manual` with two swept parameters in `params`, or `auto` for the two most sensitive. `surfaceGridSize` is 3 or 5.
- `rankMetric`: `sharpe`, `sortino`, `profit_factor` or `total_return`. Beside a `car_mdd` objective use `sharpe`.
- Values are rounded to what the parameter accepts. Two steps that land on one value are tested once, and one that lands on the set value or out of range is reported, not run.

## Resolution

A parameter counts only when it affects a trade under the node's current settings. One that doesn't count is a run problem for both validations.

## Run problems a sweep raises

- A parameter that doesn't affect a trade.
- A range outside the tunable range.
- A value that breaks the node's own rules, or a stop percentage of 100 or more.
- `surfaceAxes` with a parameter that isn't swept, or the same one twice.

`run_backtest` names each one. Fix it and save with the current revision.
