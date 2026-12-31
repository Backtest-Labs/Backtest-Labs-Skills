# Mapping a script to nodes

Confirm the fields with `get_document_reference` before writing a config.

## Indicators

Most indicators have a node of the same name. These don't:

| Script | Node type |
|---|---|
| `ta.sma`, `ta.rma` | `ma` |
| `ta.highest` or `ta.lowest` channel | `donchian_channels` |
| `close`, `open`, `high`, `low`, `hl2`, `hlc3`, `ohlc4`, `close[1]` | `price` |
| a constant | `numeric_value` |
| arithmetic on series | `math` |
| `ta.change`, `ta.roc`, `ta.stdev`, `ta.linreg`, `ta.cum`, a shift | `transform` |

An indicator node can turn its own threshold or crossing into a signal. Use that when it matches the script's condition, and the nodes below when it doesn't.

## Conditions

| Script | Node type |
|---|---|
| `ta.crossover(a, b)`, `ta.crossunder(a, b)` | `crossover_detection` |
| `a > b`, `>=`, `<`, `<=`, `==`, `!=` | `relation` |
| `cond1 and cond2`, `cond1 or cond2` | `and`, `or` |
| `cond2` within N bars after `cond1` | `sequence` |
| wait N bars after a signal | `wait` |
| a value held from entry (`var entry = close`) | `capture` |
| time of day or weekday | `schedule` |

## Orders and exits

| Script | Backtest Labs |
|---|---|
| `strategy.entry` long, and the close of a short | `buy` |
| `strategy.close` of a long, and a short entry | `sell`; a short needs `execution.margin.enabled` |
| `strategy.exit` with `stop`, `limit` or `trail_points` | `stop_loss`, `profit_target`, `trailing_stop` |
| `default_qty_type` | the order node's sizing |
| `pyramiding=N` | buys in a row merge into one position; N is not enforced |
| commission, slippage | `execution.commission`, `execution.slippage` |

## No node

Tell the user about these before building:

- a second timeframe (`request.security`)
- logic inside a bar (`calc_on_every_tick`, `barstate.isrealtime`, `varip`)
- loops and arrays kept across bars
- sizing from the equity curve beyond a percentage of it
- limit orders that stay open for several bars
- several partial exits from one signal
- any indicator without a node (`read_docs` page `nodes-overview` lists them all)
