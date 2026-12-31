# Engine rules that change how a result reads

- **Fills are at the next bar's open.** A signal on the last bar is dropped. An order waits for a bar with a trade or a price move, and under volume-based slippage for a bar with volume.
- **Each ticker is its own backtest,** with its own `starting_cash`. There is no combined equity or drawdown.
- **Buys in a row merge** into one position at the average entry, under one `chain_id`.
- **Costs.** Commission is per fill. Volume-based slippage is a fixed half-spread plus an impact that grows with the order's share of volume. Margin interest and borrow cost are their own rows in the log.
- **Holding periods.** Min Hold refuses an earlier exit, except a margin call or Max Hold. Max Hold closes at the open of the first bar after the time is up.
- **Annualization** uses 252 periods a year for stocks, 365 for crypto, 52 for weekly and 12 for monthly, times bars per day on intraday. Sharpe and Sortino subtract the risk-free rate (auto: 2% stocks, 0% crypto).
- **Risk anchor.** `portfolio.risk_anchor` sets the risk that R multiples are measured in. It never closes a trade.
- **Warm-up.** Indicators are ready from the first bar, and the period is not shortened.
- **Crosses need a previous value,** so an indicator's first bar never signals.
- **Bars.** Stock intraday bars start at 09:30 ET: seven 1h, two 4h or one 12h a session. A stretch with no trade repeats the last close with zero volume. Crypto bars start on the hour UTC. `BASE/QUOTE` averages the exchanges by volume, and `BASE/QUOTE@EXCHANGE` uses one.
- **Dividends** are separate from the price. With DRIP on they buy shares. Shorts pay them.
- **Delisting.** The backtest ends at the ticker's last bar, and an open position keeps its last price.
- **Short sales** need margin. The account is called at `call_threshold` and liquidated at `maintenance_requirement`.
- **Minimum trade amount.** Smaller orders are refused, and `reserved_cash_value` stays out of new positions.
