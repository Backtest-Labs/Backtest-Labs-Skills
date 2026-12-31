# Save refusals and run problems

An error refuses the save and nothing is stored. A run problem is saved, but `run_backtest` refuses the strategy until it is fixed. Both name the path of the value.

## Errors (the save is refused)

| Refusal | Fix |
|---|---|
| A character in `strategy_name` that isn't a Latin letter, digit, space or standard punctuation, such as an em dash | Replace it. |
| A `validation` section missing a validation | Send all ten with every key, or leave the section out. |
| A global section with a missing or unknown key | Send exactly the skeleton's keys. `execution_mode` and `execution_interval` may be left out. |
| `execution_mode` or `execution_interval` that doesn't match the interval | Leave both out. |
| `years_value` set for another period definition, or extra keys under `last_n_years` | Send only the keys of the definition used. |
| A value of the wrong type, outside its range or not in its list; a whole number written as 12.0 | Match the field in the document reference. |
| A ticker listed twice, stocks with crypto, or crypto pairs in different quote currencies | One asset class and one quote currency. USD, USDT, USDC, DAI and FDUSD count as one. |
| More than two entries, or a malformed one, in `walkForward.selectedParams`; `surfaceAxes` without a valid mode | Follow `validation_settings` in the document reference. |

## Run problems (saved, refused to run)

| Problem | Fix |
|---|---|
| No ticker, an unknown one, or a `daily_only` one on an intraday interval | `search_tickers`. |
| A `required_to_run` input with no wire | Wire it. |
| No Buy or no Sell node | Add it. |
| A node the interval doesn't support | Change the interval or drop the node. |
| A short sale without margin | Set `execution.margin.enabled`, or use `exit_long`. |
| A setting outside its range, blank, or with a fraction where a whole number is needed | Use the field's bounds. |
| Margin values out of range, `call_threshold` below `maintenance_requirement`, or maintenance at or above 100 / leverage | Checked only with margin on. |
| A Walk Forward range outside `tunable_keys`, or one that breaks a node's own rules | Narrow the range. |
| A stop, target or trailing percentage of 100 or more on a long | Lower it. |

## Reading a refusal

`strategy_graph.nodes[i].data.config.<key>` is a node field. `data_source`, `backtest_period`, `portfolio` and `execution` are global settings, and `validation.<name>.<key>` is a validation setting. Fix only what is named and resend the whole document.
