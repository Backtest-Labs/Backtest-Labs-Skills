---
name: backtestlabs-robustness-audit
description: Runs a Backtest Labs strategy once with every validation the plan includes switched on, then reads the ten results in a dependency order into a scorecard that states what each test shows and the question it leaves open, with no verdict. Use when the user asks whether a strategy holds up, is overfit, is robust, would survive live trading or higher costs, or wants the full validation suite. Not for a single validation's meaning (reading-backtest-results), for choosing parameter values (walk-forward-parameter-selection) or for trades made outside Backtest Labs (analyzing-uploaded-trades).
---

# Robustness audit on Backtest Labs

Ten validations, each answering one question, run on the same backtest. Read alone, each is a number with a score beside it. Read in order, they separate four different reasons a backtest can look better than the strategy is: too little data, a result made in one period, a parameter choice that was the best of many, and frictions the simulation did not charge. This skill is that order.

## Workflow

1. **Plan and budget.** `get_account`: `validations.available` (the ones the plan includes) and `backtest_runtime.remaining_seconds`, or `wallet.balance` on Pay-Per-Run. The full suite re-runs the backtest many times: Walk Forward runs every parameter combination on every window, Overfitting runs the trial pool over the full period, Sensitivity runs every variation, Cost Stress six levels, Execution Robustness ten runs (the baseline and nine delays). The only wall-clock figure is the server's `estimate` label (such as "under 5 min"): `run_backtest` answers it, with `check_only` true before anything starts, along with the `price` on Pay-Per-Run. Before the start, give the backtest count from the settings (combinations times windows for Walk Forward, trials for Overfitting, variations for Sensitivity, six and ten for the two fixed ones) and the time remaining this month or the price; do not invent minutes.
2. **Read the strategy.** `get_strategy` for the document and `revision`. Note the node types and their `tunable_keys` (`get_document_reference` with the types) because Walk Forward needs at least one swept parameter and the sweep must respect the node's own rules (a fast period below the slow one, oversold below overbought).
3. **Set the validation section** per `references/audit-settings.md`. Start from the strategy's own `validation` section, not from the skeleton: a saved strategy usually carries settings the owner chose, with some validations possibly switched off, and the audit keeps them (its Walk Forward parameters, objective, ranking metrics, spread and grid) and only switches each validation on. Fill a setting from the audit defaults only where the saved section has none, and list in the report every setting the audit changed from the saved value, with the old and new value. Walk Forward needs at least one swept parameter: keep the saved ones, else one or two keys that shape the entry or exit, at most five steps each. Keep everything else in the document unchanged. Save as a copy with `create_strategy` named `<name> audit` so the baseline run and document stay, or `update_strategy` with the revision when the user wants the audit on the strategy itself.
4. **Run.** `run_backtest` with `check_only` true first: `validations_not_run` lists the validations the run would go without and why (`not_in_plan`, `off`, `no_tunable_parameter`, `every_parameter_zero`, `variation_too_narrow`, `spread_too_narrow`, `no_parameter_selected`, `period_too_short`). Fix an `off`, `no_parameter_selected`, `variation_too_narrow` or `spread_too_narrow` one in the document (a wider `variationPercent` or `spreadPercent` for the last two), and tell the user the rest before the start. Then `run_backtest`; `get_run_status` with `wait_seconds` 60 until done. A `cancelled` status with a `stop_reason` means Backtest Labs stopped it, at the month's runtime or when the balance ran out; report the reason it gives.
5. **Read in order** from the `get_results` overview (every validation's headline block sits under `tickers.<ticker>.validations`); fetch a full section only for a row-level question:
   1. Sample: `closed_trades`, `coverage`, `data_sufficiency` (summary section), each validation's `score` with its `low_confidence` flag. A score marked low confidence is read before the values it sums up.
   2. Across time: `hold_out`, `rolling_window`, `walk_forward`.
   3. Selection: `parameter_sensitivity`, `overfitting`.
   4. Path: `monte_carlo`, `trade_sequence`.
   5. Frictions: `cost_stress`, `execution_robustness`.
   6. Conditions: `market_regime`.
6. **Cross-read** with `references/scorecard-rubric.md`: the pairs that explain each other (a good hold-out with a high PBO, a passing WFE with jumpy parameters, cost survival with short holds and high execution sensitivity).
7. **Report** the scorecard. Each row: the test, the numbers that matter, the app's score for it (`score.state` and `score.total`, with `low_confidence` when set) named as the app's score, and the question the test leaves open. End with what the tests together do and do not establish, and the skill that would answer the largest open question.

## Scorecard

```
Strategy: <name>, <ticker>, <interval>, <period>; <n> closed trades; coverage <bars>
Validations that ran: <list>; not run: <list with reason>
Settings changed from the saved strategy: <setting: old to new>, or "none"

Sample        closed trades <n>; bar returns <n>; scores marked low confidence: <validations, or "none">
Hold-out      split <date>; Sharpe IS <x> / OOS <x>; CAGR change <x> pp; max DD IS <x> / OOS <x>; OOS trades <n>; score <state> <total>
Rolling       <k>/<n> windows profitable; <m> beat buy and hold; worst excess <x> pp (<window dates>); trend <improving|recovering|stable|weakening|degrading>; score <state> <total>
Walk forward  WFE <x>% (common passing line 50%); stitched OOS <x>% vs buy and hold <x>%; <k>/<n> OOS windows profitable; parameters jumpy <yes|no>; score <state> <total>
Sensitivity   metric <name>; baseline <x>; worst <x>; most sensitive <param> (<max adverse change>); <completed>/<requested> variations; score <state> <total>
Overfitting   PBO <x>%; DSR <x>%; OOS loss <x>%; trials <n>; track record met <yes|no>; score <state> <total>
Monte Carlo   final equity rank <x>; CI <lower> to <upper>; max DD actual <x>% vs median <x>% / p5 <x>%; P(profit) <x>%; risk of ruin <x>%; score <state> <total>
Sequence      drawdown rank <x>; loss streak actual <n> vs median <m> / p95 <p>; time underwater actual <n> vs p95 <p>; risk of ruin <x>%; score <state> <total>
Cost stress   breakeven <x>x or "beyond 3x"; net profit 1x <x> / 2x <x> / 3x <x>; profit change per 1x <x>%; score <state> <total>
Execution     baseline Sharpe <x>, avg delayed <x>, worst <x> (<run>); significance <label>; score <state> <total>
Regime        total return uptrend <x>% / downtrend <x>%; low vol <x>% / high vol <x>%; spread trend <x> pp, vol <x> pp; score <state> <total>

What holds together: <two or three sentences from the cross-read>
Open questions: <each with the skill or run that answers it>
```

Report what each test shows. A score is quoted as the app's score, with the parts that made it when the user asks why. No verdict on whether to trade it, no sizing advice.

## References

- `references/audit-settings.md`: the validation section for the audit, with the Walk Forward parameter format and the runtime it implies.
- `references/scorecard-rubric.md`: per test, the numbers that matter, the trap, and the cross-reads.
