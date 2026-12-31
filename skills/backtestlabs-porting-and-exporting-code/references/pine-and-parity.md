# Parity

## Parity: engine, TA-Lib, Pine

The engine follows TA-Lib, and the Python export matches it on every warm bar. Pine's `ta.*` functions match in nearly all cases.

## Timing

Signals fire on the bar that meets the condition, and neither export shifts them. The backtest fills on the next bar's open. A script that fills on the signal bar's close, or uses `calc_on_every_tick`, times its fills differently.

## Reconciling signal counts

The export has more signals than the backtest has trades. The engine skips a sell with no position, a buy with no cash and a signal on the last bar, and merges buys in a row. To compare, count buy signals while flat and sell signals while long.
