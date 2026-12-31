# Settings and defaults

A global section left out of the document takes the defaults below. A section you send needs every one of its keys and no others.

## Interval and period

| Setting | Default | Notes |
|---|---|---|
| `data_source.interval` | `1d` | Use the user's. If none is given or implied, use `1d` and say so. Leave out `execution_mode` and `execution_interval`. |
| `backtest_period` | last 100 days | When the user gives none, choose 3 years for 1d, 1w and 1mo, 1 year for 1h to 12h, and 3 months for 1m to 30m. |
| Intraday span | the plan's cap | `get_account.limits.intraday_max_span_months`. A longer period is trimmed on save. |
| `date_range` | the user's dates | `YYYY-MM-DD`, start before end. |

`last_n_units` takes `value` and `unit` (`days` or `months`). `last_n_years` takes only `years_value`, which can be a fraction. `date_range` takes `start_date` and `end_date`. `years_value` is null for the other two.

Stock intraday bars count from 09:30 ET: seven 1h bars a session, two 4h bars, one 12h bar. Crypto bars start on the hour UTC, every day. `extended_hours` true adds every hour the feed trades, with bars of 1h and longer counted from 20:00 ET; before 7 December 2026 it holds 08:00 to 17:00 ET.

## Portfolio

| Setting | Default | Meaning |
|---|---|---|
| `starting_cash` | 100000 | per ticker |
| `reserved_cash_type` / `reserved_cash_value` | `percentage` / 0 | cash kept out of new positions |
| `minimum_trade_amount` | 10 | smallest order that fills |
| `fractional_shares` | true | |
| `risk_anchor` | `fixed_percentage`, 2 | the unit of R; it never closes a trade |
| `risk_free_rate` | `auto` | 2% for stocks, 0% for crypto |
| `annualization_base` | `auto` | 252 for stocks, 365 for crypto, times bars per day on intraday |
| `rolling_metrics_window` | `auto` | 3, 6 or 12 months; `auto` is 6 for a year or longer, else 3. A backtest no longer than the window has no rolling metrics |

## Execution

| Setting | Default | Meaning |
|---|---|---|
| `commission` | `fixed`, 0 | per fill; also `percentage` of value or `per_share` |
| `slippage` | `volume_based`, 0.05 | a 0.05% half-spread, plus an impact that grows with the order's share of volume, capped at 0.75% |
| `margin` | off | on allows borrowing up to `leverage_ratio` and short sales |
| `holding_periods` | 0 | Min Hold refuses earlier exits; Max Hold closes the position when it is up |
| `risk_management.delisting_behavior` | `hold_last_price` | no effect |
| `features.drip_enabled` | true | dividends buy more shares, stocks only |

Fills are at the next bar's open. A signal on the last bar is dropped. Buys in a row merge into one position at the average entry.

## Sizing (on the Buy and Sell nodes)

- **Buy:** `long`, `market`, `percent_cash` 100.
- **Sell:** `exit_long`, `market`, `percent_position` 100.

## Validations in the skeleton

All ten are on: Monte Carlo and Trade Sequence with 1000 runs, Hold-Out at 0.5, five rolling windows, and the rest at their defaults. Walk Forward runs only once `selectedParams` names a parameter. The save switches off what the plan lacks.

## What the plan trims on save

Tickers, benchmarks and intraday periods past the plan's limits, and validations it lacks. The saved document in the answer shows what is left. Report the difference.
