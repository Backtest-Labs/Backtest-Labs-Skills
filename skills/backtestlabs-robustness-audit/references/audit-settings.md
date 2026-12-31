# Audit settings

Use these where the saved strategy has no setting of its own. The `validation` section needs all ten validations with every key. The accepted ranges are in the document reference's `validation_settings`.

| Validation | Audit settings |
|---|---|
| `monteCarlo` | `simulations` 1000, `confidenceLevel` 0.95 |
| `tradeSequence` | `permutations` 1000 |
| `marketRegime`, `costStress`, `executionRobustness` | on, nothing to set |
| `holdOut` | `splitRatio` 0.5 |
| `rollingWindow` | `numWindows` 5, `mode` `non_overlapping` |
| `parameterSensitivity` | `variationPercent` 15, `variationsPerParam` 4, `parameterScope` `all`, `surfaceGridSize` 3, `surfaceAxes` auto, `rankMetric` `sharpe` |
| `overfitting` | `nTrials` 50, `spreadPercent` 20, `cscvSlices` 16, `rankMetric` `sharpe` |
| `walkForward` | `mode` `rolling`, `numRuns` 10, `oosPercent` 20, `objective` `car_mdd`, one or two `selectedParams` |

Set `exportTrades` to false where it exists.

## Choosing the Walk Forward parameters

- Pick one or two `tunable_keys` the strategy turns on: the entry indicator's period or threshold, a stop or a target. A list item is named `periods[0]`.
- The parameter has to affect a trade. One that only changes a drawn line is a run problem.
- Keep `min` and `max` inside the tunable range, with 1 to 5 `steps`. Every value tried must keep the node's own rules, such as a fast period below the slow one.
- Two parameters at five steps are 25 combinations per window, so 250 backtests on 10 windows. Tell the user the count.

## Overfitting and Sensitivity

Overfitting varies every nonzero parameter together. Sensitivity moves each one alone. Keep `parameterScope` at `all`: a parameter set to 0 is reported as invalid and costs nothing. Use `selected` only when the user names the parameters.

`car_mdd` isn't offered for Sensitivity or Overfitting, so the defaults use different metrics. Say so in the scorecard. When the user names `sharpe` or `profit_factor`, use it for all three.

## Rolling window mode

`non_overlapping` is stricter, because one good stretch lifts one window only. Keep the saved mode unless the user asks for the other, and say which one the scorecard used.
