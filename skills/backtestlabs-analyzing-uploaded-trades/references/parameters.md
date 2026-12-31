# The parameters of an import

`analyze_trades` answers `import.parameters`, one entry per key: `{key, state, value, source}`. Pass the user's values back in `parameters`, an object by key. An unknown key or a value of the wrong type is refused with the path of the value. `read_docs` page `trade-analyzer-settings` describes each setting as the Trade Analyzer page shows it.

## States

| `state` | Meaning |
|---|---|
| `filled` | A value is in effect; `source` says whose it is. |
| `needed` | No value, and the analysis cannot run without one. Listed under `needed.parameters`. |
| `unused` | No value and none needed as the import stands. `interval` turns needed once a symbol is matched to a ticker. |
| `pending` | It waits on a needed setting: every other setting while `columns` or `date_order` is needed; then the sizing and the period until the time zone and the point values are given, and the sizing until the starting capital and the P&L basis are. Settle the needed keys and check again. |

## Sources

| `source` | Meaning | What to do |
|---|---|---|
| `user` | The value passed in `parameters`. | Nothing. |
| `file` | The file states it. | Trust it unless the user says the file is wrong. |
| `estimate` | Worked out from figures in the file. | Show it to the user and ask them to confirm. |
| `trades` | What the trades themselves show (the sizing, and the period of a file that states none). | Show it when Monte Carlo or Trade Sequence matters to the question. |
| `default` | Nothing in the file bears on it. | Show it; ask when it changes a figure the user cares about. |

## Keys

| Key | Value | Needed when | What it changes |
|---|---|---|---|
| `time_zone` | An IANA name such as `America/New_York`, or `UTC`. | The file's times are clock times with no zone. | Which bars each trade is valued on, and each day's boundary. |
| `starting_capital` | A number above zero, in the file's currency. | The file neither states nor implies it. | Every percentage, the drawdown, and the equity each validation starts from. |
| `interval` | `1m`, `3m`, `5m`, `10m`, `15m`, `30m`, `1h`, `2h`, `4h`, `12h`, `1d`, `1w` or `1mo`. | The file does not state it and its trades can be valued on price data (a symbol is matched to a ticker). | The bars each trade is followed on and the grid returns are scored on. |
| `pnl_basis` | `net` (P&L already after commission and swap) or `gross` (before them). | The file carries costs and does not say. | Whether costs are taken off each trade's P&L. |
| `date_order` | `dmy` or `mdy`. | A date such as 03/04/2026 reads either way and the file does not settle it. | Every date. An order the file's dates contradict is refused. |
| `sizing` | `fixed` or `percent_of_equity`. | Never. | How Monte Carlo, Trade Sequence, Hold-Out, Rolling Window and Cost Stress replay each trade. |
| `period` | `{"start": ..., "end": ...}`, both given, each a date (`YYYY-MM-DD`) or a date and time. | Never. | The time range the trades are measured over. |
| `commission` | Money per closed trade, entry and exit together; zero or above. | Never. Cost Stress needs it or `slippage` above zero when the file has no costs. | The commission of every closed trade when the file gives one on each (the user's value replaces the file's, and a net P&L of the file's own moves by the difference); otherwise of the closed trades the file gives none for. |
| `slippage` | Money per closed trade, entry and exit together; zero or above. | Never. | Set on the trades as commission is. It changes no P&L unless the file deducts its own slippage beside its prices. |
| `rolling_metrics_window` | 3, 6 or 12, in months. | Never. Without it, 6 for a period of a year or longer (up to a week short counts), 3 for a shorter one, and 6 for trades with no dates. | How far back each point of the rolling metrics looks. |
| `versions_tried` | A whole number from 1 to 1,000,000,000. | Never. | How many versions of the strategy the user tested before choosing this one, counting every change to its rules or settings. It gives the headline its Deflated Sharpe and changes nothing else. Ask the user; leave it out when they give no number, and never estimate it. |
| `symbols` | `{"<file symbol>": "<ticker>" or null}`; the file symbol is `""` for a file that names none. | Never. Market Regime, buy and hold and valuing on price data need a ticker. | Which ticker's price data a file symbol is valued on; `null` unmatches a wrong match. |
| `point_values` | `{"<file symbol>": <number above zero>}`. | A trade's P&L has to be worked out from prices and no point value is known. Listed under `needed.point_values`. | The money a one-point price move is worth for the symbol (futures and other contracts). |
| `columns` | `{"sheet": n, "header_row": n, "mapping": {"<field>": [column positions]}}`, all three given; `sides` (`{"<value>": "long" | "short" | "none"}`, none leaving those rows out) when `import.columns.sides` lists side values it does not know. | A table whose column names make up no trade list. | Which column holds each trade field. |

## Tickers

A ticker is written as Backtest Labs stores it: a stock symbol such as `AAPL`, or a crypto pair as `BASE/QUOTE` such as `BTC/USDT`. `search_tickers` finds it. A file symbol with no ticker is still analyzed: its trades are booked at their exits, and Market Regime does not run for it.

## Columns

`import.columns` is set for a file read by its column names: it shows the header and the first rows, and the columns found by name. The fields a mapping names are `symbol`, `side`, `quantity`, `entry_time`, `exit_time`, `entry_price`, `exit_price`, `pnl`, `pnl_fraction` (P&L as a fraction, 1 = 100%), `commission`, `swap`, `mae` and `mfe` for one trade per row, and `time` and `price` (a fill's) and `amount` (its cash amount) for one execution per row. A time field takes up to two columns (a date and a time); commission takes any number, which are summed. A trade list needs a P&L column, or an entry price, an exit price, a quantity and a side. Write `columns` from `import.columns`: its `sheet`, its `header_row` and its `mapping` with the positions the user corrects, and nothing else of it (`layout`, `headers` and `sample_rows` are refused).

## What is never guessed

The time zone, the starting capital, the P&L basis and a point value change the results and cannot be read from the trades. Ask the user. When the user does not know (a statement from a broker they no longer use), say which figures rest on the assumption and carry it into the report's open questions.
