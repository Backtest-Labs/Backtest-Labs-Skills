# Reading an upload

Every answer carries `units`, which defines each value name it uses, and `reason_codes` when it carries a reason code. Those legends are the definition; this page says where to look and how the blocks relate. `read_docs` page `trade-analyzer-report` describes each figure and chart as the report shows it.

## The overview (`get_upload_results` with the upload id alone)

| Block | Holds | Read it for |
|---|---|---|
| `upload` | File name, format, stored and last changed, closed and open trades, long and short counts, first and last time, currency, starting capital, net P&L of the closed trades, total return, `sizing` with its source, the analyses' settings, `cash_flow_total` (P&L outside the closed trades: dividends, interest, fees) and `deposit_total`. | What was analyzed. |
| `parameters` | Every setting with its state, value and source. | Which values were the user's, the file's, estimated or defaults. |
| `symbols` | Each file symbol, its ticker and asset class, its point value, its closed trades. | Which symbols have price data behind them. |
| `validity` | `basis`, `scoring`, `coverage` (per symbol: its trades, how many were valued on price data and on which prices, and why the rest were not), `warnings`, `unavailable`, `span_too_many_bars`, `placement_problem`, and `reasons` for the results' null values. | Whether the figures can be read as they stand. Always first. |
| `headline` | Net profit, total return, max drawdown, Sharpe ratio, `deflated_sharpe_probability` (0 to 1: how well the Sharpe ratio holds up after accounting for `versions_tried`, null with a reason when no count was given or it has too few returns), win rate, profit factor, closed trades, `benchmark` (the buy and hold of the file's one symbol, or null with a reason). | The report's headline. |
| `validations` | Per validation: `success` and its `score`, or the stored refusal (`success` false, `error`, `reason`); null with a note when it has not run. | Which validations ran and what each scored. |
| `sections` | The sections this upload can answer. | What to ask `get_upload_results` for next. |

`headline.net_profit` is final equity less the starting capital and includes the P&L outside the closed trades; `upload.total_net_pnl` is the closed trades alone. They differ by `cash_flow_total`, and by the value of an open trade that is followed on price data.

An upload whose trades cannot be placed in time has a shorter headline, in trade order: final equity, total return, max drawdown, the longest losing streak and the trade count.

## Scores

A validation that ran has a `score`:

- `parts`: each with a `key`, a `weight` (the weights sum to 100) and a `value` from 0 to 100.
- `total`: the weighted parts, 0 to 100; null when the score's `state` is `info`.
- `checks`: conditions a pass also needs, each `passed` true or false.
- `lines`: the `fail` and `pass` lines on the total. Under the fail line the state is fail; at or above the pass line (above it when `pass_at_line` is false) with every check passed it is pass; anything else is warning.
- `state`: pass, warning, fail, or info (not scorable; `reason` says why).
- `low_confidence`: true when the trades are under the validation's floor (too few trades, or a period with none).

| Validation | Parts | Checks |
|---|---|---|
| Monte Carlo | `profit_holds` (simulations ending above the starting capital), `worst_case_drawdown` (the drawdown 5% of simulations go beyond, against the trades' own: 100 no deeper, 50 double, 0 triple), `chance_of_ruin` (simulations that fall to half the starting capital: 100 none, 0 at 10%) | `profit_above_65_percent` (of simulations) |
| Trade Sequence | `worst_case_drawdown` and `chance_of_ruin` as Monte Carlo's, over the orderings; `trade_order` (orderings that drew down no further than the trades' own order: 100 at half or more, 0 at none) | `ruin_under_5_percent` (of orderings) |
| Hold-Out | `return_kept`, `sharpe_kept`, `drawdown_kept` (out-of-sample against in-sample) | `in_sample_made_money`, `out_of_sample_made_money` (return and Sharpe above 0) |
| Rolling Window | `periods_made_money`, `profit_kept_after_losses`, `gains_spread` (how evenly the gains are shared), over the periods the windows cover, each once | `no_period_over_half` (of the net profit) |
| Market Regime (per file symbol) | `trend`, `volatility` (profit kept across that axis's regimes) | `half_of_trend_profit_kept`, `two_volatility_levels_made_money` |
| Cost Stress | `cost_cushion` (the break-even cost multiple, 1x at 0 to 3x at 100), `profit_kept_at_double_costs` | none |

Report a score as its state with the parts that made it, never as a single grade. Hold-Out can score 100 on what was kept and still be a warning: the parts compare the two periods, the checks ask whether each period's return and Sharpe ratio are above zero, so a period with a profit and a Sharpe ratio under zero fails its check. A validation's section also carries that validation's own labels (Rolling Window's trend, Cost Stress's cost sensitivity); the score is the upload's summary, and a label is not its state.

## Validation sections (`section` set to the validation's name)

Each holds the validation's stored payload (every figure and table the report shows for it), its score and the settings it ran with. Market Regime answers one file symbol per call; pass `symbol` when it ran for several. What to read first:

| Section | First look |
|---|---|
| `monte_carlo` | The final equity percentile and range at the confidence level, the median and worst-case max drawdown, against `original_metrics` (the trades in their own order). |
| `trade_sequence` | The trades' own max drawdown, longest losing streak and longest drawdown, each with its percentile among the orderings. |
| `hold_out` | The in-sample and out-of-sample rows side by side (return, profit factor, average trade, Sharpe, win rate, max drawdown, and closed trades as `sell_trades`) and the split date. The `degradation` values are signed fractions, not percent; negative is worse out-of-sample. |
| `rolling_window` | The windows table, profitable windows, the worst window and the best window's share of the gains. |
| `market_regime` | Return by trend regime and by volatility regime (`result.regimes`), the regime matrix, and each regime's `bar_count` against the result's for the share of the period spent in it. |
| `cost_stress` | Under `details`: net profit before costs and costs paid (divide for the share), and the break-even multiple; under the payload, the row per cost level up to 3x. |

## Result sections

| Section | Holds |
|---|---|
| `equity` | Return statistics, the performance figures, the bar return distribution, the buy and hold's figures. |
| `drawdowns` | Drawdown statistics and the ten deepest underwater periods with dates. |
| `returns` | Weekly, monthly, quarterly and yearly returns beside the buy and hold's; best and worst day and month. |
| `calendar` | Each day's return, P&L and fills for one calendar year; pass `year` when the upload spans several. The statistics beside it are of every year. |
| `trade_distribution` | Closed-trade statistics, streaks, the P&L histogram, the average holding time. |
| `exposure` | All tickers together and each one; needs every trade valued on price data (each symbol matched to a ticker whose prices cover its trades). |
| `turnover` | Turnover and the cost totals the file supports. |

A section the upload does not hold is refused with the reason (no price data, trades that cannot be placed in time, a validation that did not run).

## Closed trades (`get_upload_trades`)

One row per closed trade in the order they closed, 200 rows a page: `trade`, `symbol`, `ticker`, `side`, `quantity`, `entry_time`, `exit_time`, `entry_price`, `exit_price`, `pnl` (net), `return_pct`, `commission`, `slippage`, `swap`, `mae`, `mfe`, `holding_hours`. An empty cell is a value the trade does not have; `notes` says why a column is empty on every row. MAE and MFE are measured on the price data a trade is valued on, and are otherwise the file's own when it gives them.

## Charts (`get_upload_chart`)

Pages: `returns` (equity curve, returns distribution, monthly returns), `drawdown`, `trade_distribution` (MAE against MFE in money, the trade P&L histogram), `rolling_metrics`, `exposure`, `validation_monte_carlo`, `validation_trade_sequence`, and, on an upload they ran on, the four plan validations' pages. Market Regime has one timeline per file symbol; with more than four symbols, ask for one chart per call. Use `visuals` false unless the shape itself is the question.
