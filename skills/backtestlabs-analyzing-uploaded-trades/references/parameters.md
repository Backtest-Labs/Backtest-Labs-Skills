# The parameters of an import

`import.parameters` has one entry per setting. Send the user's values back in `parameters`, by key. `read_docs` page `trade-analyzer-settings` describes each one.

## States

| `state` | Meaning |
|---|---|
| `filled` | It has a value. |
| `needed` | The analysis can't run without a value. |
| `unused` | No value and none needed yet. `interval` can turn needed once a symbol has a ticker. |
| `pending` | It waits on a needed setting. Settle that one and check again. |

## Sources

| `source` | Meaning | What to do |
|---|---|---|
| `user` | Passed in `parameters`. | Nothing. |
| `file` | The file states it. | Trust it unless the user disagrees. |
| `estimate` | Worked out from the file. | Ask the user to confirm it. |
| `trades` | What the trades show. | Show it when it affects the question. |
| `default` | Nothing in the file says. | Show it. |

## Keys

| Key | Value | Needed when | What it changes |
|---|---|---|---|
| `time_zone` | An IANA name such as `America/New_York`, or `UTC` | The file's times have no zone | The bars each trade is valued on |
| `starting_capital` | A number above zero, in the file's currency | The file doesn't state or imply it | Every percentage and drawdown |
| `interval` | `1m`, `3m`, `5m`, `10m`, `15m`, `30m`, `1h`, `2h`, `4h`, `12h`, `1d`, `1w` or `1mo` | The file doesn't state it and a symbol has a ticker | The bars each trade is followed on |
| `pnl_basis` | `net` (after commission and swap) or `gross` | The file has costs and doesn't say | Whether costs are taken off the P&L |
| `date_order` | `dmy` or `mdy` | Dates read either way | Every date |
| `sizing` | `fixed` or `percent_of_equity` | Never | How the validations replay each trade |
| `period` | `start` and `end`, each a date or a date and time | Never | The time range measured |
| `commission` | Money per closed trade, entry and exit together | Never; Cost Stress needs it or `slippage` when the file has no costs | Each trade's commission. It replaces the file's when the file gives one on every trade, else it fills the gaps |
| `slippage` | Money per closed trade, entry and exit together | Never | Costs only. The P&L stays the same unless the file deducts its own slippage |
| `rolling_metrics_window` | 3, 6 or 12 months | Never; 6 for a year or longer, else 3 | How far back the rolling metrics look |
| `versions_tried` | A whole number from 1 | Never | The Deflated Sharpe only. Ask how many versions of the strategy the user tested, and never estimate it |
| `symbols` | `{"<file symbol>": "<ticker>" or null}`, with `""` for a file that names none | Never; Market Regime and buy and hold need a ticker | The price data each symbol is valued on |
| `point_values` | `{"<file symbol>": <number above zero>}` | P&L has to be worked out from prices | What a one-point move is worth |
| `columns` | `sheet`, `header_row` and `mapping` (`{"<field>": [column positions]}`); `sides` when the file's side values aren't known (`long`, `short`, or `none` to leave the rows out) | The column names don't make up a trade list | Which column holds each field |

## Tickers

Write a ticker as `search_tickers` gives it, such as `AAPL` or `BTC/USDT`. A symbol without one is still analyzed: its trades are booked at their exits, and Market Regime is left out.

## Columns

`import.columns` shows the header, the first rows and the columns found. Send back its `sheet`, `header_row` and the corrected `mapping`, and nothing else from it.

- **One trade per row:** `symbol`, `side`, `quantity`, `entry_time`, `exit_time`, `entry_price`, `exit_price`, `pnl`, `pnl_fraction` (1 = 100%), `commission`, `swap`, `mae`, `mfe`.
- **One execution per row:** also `time`, `price` and `amount`.

A time can take two columns, a date and a time. Commission can take several, which are added up. The list needs a P&L column, or an entry price, exit price, quantity and side.

## What is never guessed

The time zone, the starting capital, the P&L basis and a point value change the results, and the trades don't show them. Ask the user. If they don't know, say in the report which figures rest on the assumption.
