# Derivations from the trade log

## Row kinds

| `action` | Row | Fields that are set |
|---|---|---|
| BUY, SHORT_ENTRY | entry | quantity, price, commission, slippage |
| SELL, SHORT_COVER | exit | all; `realized_pnl` is after slippage and both commissions, so don't subtract them again |
| DRIP | dividend turned into shares | quantity, price; `realized_pnl` 0 |
| DIVIDEND_CASH, DIVIDEND_IN_LIEU | dividend received, or paid on a short | quantity, price per share, `realized_pnl` |
| MARGIN_INTEREST | interest charged | `realized_pnl`, negative |
| SHORT_BORROW_COST | borrow cost charged | `borrow_cost`; already inside the SHORT_COVER rows |
| SPLIT | stock split | `split_factor`; `realized_pnl` is a fractional share paid in cash |
| MARGIN_CALL | the position fell below the call level | price |
| RUN | one setting of the backtest | `setting`, `setting_value` |

RUN rows come first, then the rest by chain and time. Fetch every page.

A chain is one position. Entries in a row merge, so it can hold several entries and exits. Each exit's P&L, MAE and MFE are for the units it closed, against their average entry, so the formulas below work on every exit row.

MAE and MFE run from the entry to the exit fill, which counts as the last point. `realized_pnl` is after commissions, so add the row's commission back before comparing it with MFE.

## Per closing fill

```
entry_cost      = quantity * price - realized_pnl - commission    (long)
                = quantity * price + realized_pnl + commission    (short cover)
avg_entry_price = entry_cost / quantity
return_pct      = realized_pnl / entry_cost * 100
MAE_pct         = |mae_value| / entry_cost * 100
MFE_pct         = mfe_value / entry_cost * 100
initial_risk    = realized_pnl / r_multiple                  (skip the R forms when r_multiple is 0 or empty)
MAE_R           = |mae_value| / initial_risk
MFE_R           = mfe_value / initial_risk
MFE_captured    = (realized_pnl + commission) / mfe_value    (mfe_value > 0; at most 1)
give_back_pct   = MFE_pct - return_pct
```

`initial_risk` comes from the strategy's `portfolio.risk_anchor`. It never closed a trade.

## Per chain

```
chain_cost      = sum(commission + slippage) over every fill in the chain
chain_pnl       = sum(realized_pnl) over the chain's exits            (after costs)
gross_chain_pnl = chain_pnl + chain_cost                              (before costs)
cost_share      = chain_cost / |gross_chain_pnl|                      (gross_chain_pnl != 0)
legs            = count of entry fills
```

To check the table: the exits' `realized_pnl` sums to the summary's `total_pnl`. Starting cash plus `realized_pnl` over every row plus reinvested dividends equals `final_equity`.

## Aggregates

```
gross_profit    = sum(realized_pnl where realized_pnl > 0)
gross_loss      = |sum(realized_pnl where realized_pnl < 0)|
total_cost      = sum(commission + slippage) over all fills + sum(borrow_cost) + |sum(realized_pnl over MARGIN_INTEREST rows)|
zero_cost_pnl   = sum(realized_pnl over exits) + sum(commission + slippage over all fills) + sum(borrow_cost)
cost_over_edge  = total_cost / zero_cost_pnl                        (zero_cost_pnl > 0)
loss_streak     = longest run of exits with realized_pnl < 0, in trade_id order
```

The p-th percentile is the value at rank ceil(p/100 x n) of the sorted values. Report the 50th, 75th and 90th with n.

## Windows

An exit belongs to a drawdown when its `timestamp` is between the period's `start` and `end`. Its month is the calendar month, as in `periodic_returns`.

Timestamps are the bar's start in UTC. For weekdays on a stock intraday run, convert to New York time, where a bar from 20:00 on belongs to the next day.
