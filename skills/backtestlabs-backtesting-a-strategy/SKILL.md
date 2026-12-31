---
name: backtestlabs-backtesting-a-strategy
description: Builds a trading strategy on Backtest Labs from the user's description or from a starter strategy, saves it, runs the backtest and reports a first summary. Use when the user wants to backtest, test, try, build or run a strategy, or to copy a starter or shared strategy and run it. Not for reading a finished backtest in depth (reading-backtest-results), diagnosing trades (trade-log-forensics) or exporting code (porting-and-exporting-code).
---

# Backtesting a strategy on Backtest Labs

From a description to a saved strategy, a completed backtest and a first summary. Every ticker is backtested on its own.

## Workflow

1. **Read the account.** `get_account` gives the plan's limits and the runtime or balance left. If little is left, say so before starting.
2. **Fill the spec card** below from the user's words. Take missing values from `references/settings-and-defaults.md` and tell the user which ones you chose. Ask only when a wrong guess would waste the backtest, such as an unclear interval or whether shorting is meant.
3. **Confirm the tickers** with `search_tickers`. A crypto pair is `BASE/QUOTE` for all exchanges or `BASE/QUOTE@EXCHANGE` for one. A strategy holds stocks or crypto, never both, benchmarks included.
4. **Look up the nodes** with `get_document_reference` and `node_types`, up to ten per call. Don't write a config from memory. The call without types is large, so skip it when `references/settings-and-defaults.md` covers the settings you need, and leave the sections you don't set out of the document.
5. **Build the graph.** To see how a pattern is wired, find a starter strategy that uses the same nodes (`search_hub` with `nodes`) and read it with `get_hub_strategy`. `references/graph-patterns.md` says how common patterns connect.
   - Node ids are digit strings.
   - A wire's `sourceHandle` is one of the node's output `handles`, or a line's name on a node with several lines.
   - Each output and each input takes one wire. Use a Split node to feed two inputs.
   - Wire every input marked `required_to_run`. The graph needs a Buy node, a Sell node and no cycles.
   - Leave positions out and the graph is laid out for you.
6. **Check before saving.**
   - A short sale needs `execution.margin.enabled` true.
   - Use the `cross` trigger for entries. `state` buys on every bar the condition holds.
   - The period should be long enough for a useful number of signals. Indicators are ready from its first bar.
   - The name takes up to 100 characters: Latin letters, digits, spaces and standard punctuation, no em dash or emoji. The description takes up to 500.
7. **Save** with `create_strategy`. If it is refused, fix each path it lists and resend. If it comes back with `run_problems`, fix those before running. `references/save-refusals.md` has the common ones.
8. **Run.** Call `run_backtest` with `check_only` true. Tell the user which validations won't run and why, and the price on Pay-Per-Run. Then start it and call `get_run_status` with `wait_seconds` 60 until it ends. If it failed or was stopped, report the reason it gives.
9. **Read the overview** with `get_results`, in this order: `warnings`, `coverage`, closed trades, return against the benchmark, drawdown, Sharpe, cost drag, then each validation that ran. Zero trades can be a real result. Hundreds of trades on a daily strategy usually means a `state` trigger. Monte Carlo and Trade Sequence only see closed trades, so their "actual" figures can differ from the summary's.
10. **Report** with the template below. For more, use reading-backtest-results (sections and validations), trade-log-forensics (where it loses), robustness-audit (every validation) or paper-trading-a-strategy (live prices).

## Spec card

Fill every row before saving, and note which values the user gave.

| Row | Source |
|---|---|
| Tickers and benchmarks | user; the benchmark defaults to the ticker itself (buy and hold) |
| Asset class | from the tickers |
| Interval | user, else the defaults file |
| Period | user, else the default for the interval, within the plan's limit |
| Starting cash | user, else 100000 |
| Costs | user, else the defaults |
| Sizing | user, else buy with 100% of cash and sell 100% of the position |
| Direction | long unless the user says short |
| Entry, exit, filters | the strategy's own rules, one node each |
| Risk exits | only the stop, target or trailing stop the user names |
| Validations | all ten on; Walk Forward runs once `selectedParams` names a parameter |

## Starting from a starter or shared strategy

Find a starter strategy with `search_hub`, or take the id at the end of a shared link (`/s/<id>`). Read it with `get_hub_strategy`, make the user's changes, and save it with `create_strategy` and `source_hub_id`. Keep its validation section whole. Starter strategies are built for the Professional plan, so a smaller plan trims the copy. Report what was trimmed.

## Changing a saved strategy

Read it with `get_strategy`, edit the document, and send it to `update_strategy` with its `revision`. Change one thing per backtest and compare on the same tickers, period and costs. To find the best value of a parameter, use walk-forward-parameter-selection, not one backtest per value.

## Report template

```
Strategy: <name>, <link>
Spec: <tickers> vs <benchmarks>, <interval>, <period>, cash <n>, costs <summary>, sizing <summary>
Chosen for you: <each default the user did not give>
Run: <status>; <warnings or "no warnings">; <validations that did not run, and why>
Per ticker:
  <ticker>: return <x>% vs buy and hold <y>% (<excess> pp); CAGR; max drawdown; Sharpe; <n> closed trades, win rate, profit factor; cost drag <pp>
  Validations: <one line each that ran: hold-out Sharpe and drawdown in-sample vs out-of-sample; rolling <k>/<n> profitable; Monte Carlo probability of profit and risk of ruin; sequence drawdown rank; cost stress breakeven <x>x; regime spread>
Read next: <the section or skill that answers the obvious question>
```

Report what the numbers show. Give no verdict on whether to trade it and no sizing advice.

## References

- `references/settings-and-defaults.md`: the main global settings and their defaults, the period definitions, what the plan trims.
- `references/graph-patterns.md`: how common patterns connect.
- `references/save-refusals.md`: common refusals and run problems, with the fix for each.
