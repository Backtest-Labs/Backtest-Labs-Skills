# Reading an upload

`units` and `reason_codes` in each answer define its values. This page says where to look. `read_docs` page `trade-analyzer-report` describes each figure and chart.

## The overview (`get_upload_results` with the upload id alone)

| Block | Holds | Read it for |
|---|---|---|
| `upload` | File, trades, dates, currency, starting capital, sizing | What was analyzed |
| `parameters` | Every setting with its source | Which values were estimated or defaults |
| `symbols` | Each symbol, its ticker and point value | Which symbols have price data |
| `validity` | `basis`, `scoring`, `coverage`, `warnings`, `placement_problem` | Whether the figures can be trusted. Always first |
| `headline` | Net profit, return, drawdown, Sharpe, Deflated Sharpe, win rate, profit factor, buy and hold | The main result |
| `validations` | Each score, or why it did not run | What ran |
| `sections` | What this upload can answer | What to read next |

`headline.net_profit` includes dividends, interest, fees and open trades valued on price data, so it can differ from the sum of the trades' `pnl`.

Trades that can't be placed in time have a shorter headline: total return, max drawdown and the trade count, in trade order.

## Scores

- `total`: 0 to 100, the weighted `parts`. Null when the state is info.
- `checks`: conditions a pass also needs.
- `state`: fail under the fail line, pass at the pass line with every check passed, warning in between, info when it can't be scored.
- `low_confidence`: too few trades.

| Validation | Parts | Checks |
|---|---|---|
| Monte Carlo | `profit_holds` (simulations that end with a profit), `worst_case_drawdown` (the worst 5% against the trades' own), `chance_of_ruin` (simulations that lose half the capital) | `profit_above_65_percent` |
| Trade Sequence | `worst_case_drawdown`, `chance_of_ruin`, `trade_order` (orders that drew down no further than the trades' own) | `ruin_under_5_percent` |
| Hold-Out | `return_kept`, `sharpe_kept`, `drawdown_kept` (out-of-sample against in-sample) | `in_sample_made_money`, `out_of_sample_made_money` (return and Sharpe above 0) |
| Rolling Window | `periods_made_money`, `profit_kept_after_losses`, `gains_spread` (how evenly gains are shared) | `no_period_over_half` |
| Market Regime (per file symbol) | `trend`, `volatility` (profit kept across regimes) | `half_of_trend_profit_kept`, `two_volatility_levels_made_money` |
| Cost Stress | `cost_cushion` (the break-even cost multiple), `profit_kept_at_double_costs` | none |

Report the state with its parts. Hold-Out can total 100 and still be a warning, because the parts compare the two periods and the checks ask whether each one made money.

## Validation sections (`section` set to the validation's name)

Pass `symbol` for `market_regime` when there are several.

| Section | First look |
|---|---|
| `monte_carlo` | The range of final equity and the worst-case drawdown, against `original_metrics` |
| `trade_sequence` | The trades' own drawdown and losing streak, with their percentiles |
| `hold_out` | The two periods side by side, and the split date |
| `rolling_window` | Profitable windows, the worst one, and the best one's share of the gains |
| `market_regime` | Return per regime, and `bar_count` for how much time was spent in it |
| `cost_stress` | Costs paid against profit before costs, and the break-even multiple |

## Result sections

| Section | Holds |
|---|---|
| `equity` | Return, volatility, Sortino and Calmar |
| `drawdowns` | The ten deepest, the longest and the current one |
| `returns` | Weekly to yearly returns beside buy and hold |
| `calendar` | Each day of one year; pass `year` when there are several |
| `trade_distribution` | Trade statistics, streaks and holding time |
| `exposure` | How much was invested; every symbol needs price data |

A section the upload doesn't have is refused with the reason.

## Closed trades (`get_upload_trades`)

One row per closed trade, in the order they closed. An empty cell means the trade has no value there, and `notes` says why a whole column is empty. `mae` and `mfe` come from price data, or from the file when there is none.

## Charts (`get_upload_chart`)

Call it with the upload alone to list the pages. Market Regime has one chart per symbol, so with more than four ask for one at a time. Use `visuals` false unless the user wants to see the shape.
