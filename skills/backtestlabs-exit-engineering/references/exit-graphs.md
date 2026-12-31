# Exit graphs

Take each node's keys from `get_document_reference`. For a complete strategy with these nodes, use `search_hub` with `nodes`, then `get_hub_strategy`.

## Reference price for a stop or target

Stop Loss and Profit Target measure from `data_in`. Without a wire they use the current close, so the level drifts. Wire the entry through a Capture node (`mode` `last`, `initialValue` null), which holds the close of the signal bar, one bar before the fill. The level fires on a close, and the exit fills at the next open.

```
Buy.out0 -> Capture.in0 -> Split.in0
Split.out0 -> StopLoss.data_in
Split.out1 -> ProfitTarget.data_in
StopLoss.out0 -> Or.in0 ; ProfitTarget.out0 -> Or.in1 ; Or.out0 -> Sell.in0
```

An output takes one wire. If the Buy already feeds something, put a Split after it.

## Stop loss only, keeping the signal exit

```
Buy.out0 -> Capture.in0 ; Capture.out0 -> StopLoss.data_in
StopLoss.out0 -> Or.in0 ; SignalExit.out0 -> Or.in1 ; Or.out0 -> Sell.in0
```

Set `stop_type` `percentage`, `stop_value` and `direction` `long`.

## Stop and target, keeping the signal exit

```
Capture.out0 -> Split.in0 ; Split.out0 -> StopLoss.data_in ; Split.out1 -> ProfitTarget.data_in
StopLoss.out0 -> Or1.in0 ; ProfitTarget.out0 -> Or1.in1
Or1.out0 -> Or2.in0 ; SignalExit.out0 -> Or2.in1 ; Or2.out0 -> Sell.in0
```

Profit Target takes `target_type`, `target_value` and `direction`.

## Trailing stop

It needs no reference. It follows the highest high since entry and only tightens. Set `trail_type`, `trail_value` and `direction`, and wire its signal into the Or.

## ATR distances

With type `atr` and an `atr_period`, the distance is a multiple of the ATR. To turn a percentage from the log into a multiple, divide it by the ATR as a percentage of price. The `percentage` type avoids that.

## Short positions

`direction` `short` puts the stop above the reference and the target below it, and a trailing stop follows the lowest low. The Sell that opens the short uses `direction` `short` with margin on, and the Buy that closes it uses `cover_short`.

## Saving the copy

Add the exit nodes, change `strategy_name`, and keep every other setting the same so the comparison is one change. `run_problems` must be empty before you run it.
