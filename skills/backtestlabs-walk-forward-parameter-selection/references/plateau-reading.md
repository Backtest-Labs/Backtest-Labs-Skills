# Reading the region

## Walk Forward section (`get_results`, section `walk_forward`)

`windows` has one row per window with the values chosen and its in-sample and out-of-sample results. `param_stability` has one row per parameter with the chosen `values` in order, `spread`, `max_step` and `jumpy`.

Reading:

1. **List the chosen values in order.** One value in most windows with its neighbors in the rest is a region. Values spread over the whole range mean no single value is supported: say that. `jumpy` can be set off by one odd window, so read it beside the values.
2. **`wfe_pct` falling from window to window** means the edge is fading.
3. **Few `oos_fills`** make a window's return close to chance.
4. **Compare `stitched_oos`** with buy and hold on the same bars. `walk_forward_efficiency_pct` at 100 means the out-of-sample windows earned at the in-sample rate.

## Parameter Sensitivity section (section `parameter_sensitivity`)

`parameters` has each parameter's `baseline_value`, its statistics and its `points` (`realized_value`, `metric_value`, `closed_trades`, `status`). `surface` has a cell per pair of values.

Reading a parameter's points:

1. Order the completed points by `realized_value`, with the baseline in place.
2. Set the band at 10% below the best metric. Leave out a point with far fewer closed trades than its neighbors.
3. The plateau is the longest run of neighboring values inside the band, and its middle value is the candidate. One high point with low neighbors is a peak, not a candidate. Between two middles, take the one farther from where the metric drops off.
4. If the metric is still rising at the edge of the range, say the plateau may go further.

Reading the surface:

1. Lay the cells out as a grid.
2. The region is the largest block of connected cells inside the band, and its center gives both values. A diagonal block means the ratio of the two matters, so choose on the ratio.
3. A cell that didn't complete is a hole, not a zero.

## Combining the two

| Walk forward windows | Sensitivity plateau | Decision |
|---|---|---|
| Stable, most common value inside the plateau | Present | The plateau's center. |
| Stable, most common value outside the plateau | Present | The windows' value, because it was scored out of sample. Say the surface disagrees. |
| Stable, most common value at the plateau's edge | Present, center not tried by Walk Forward | The center. Say the out-of-sample evidence is for the edge value and the confirmation run tests the center. |
| Jumpy | Present | The center. Say re-tuning would not have found it reliably. |
| Jumpy | Absent | No supported value. The question is the strategy's logic, not its number. |

Write one value per parameter into the document once, then confirm it with a hold-out run. Quote the sweep's WFE as how much of the in-sample result to expect.
