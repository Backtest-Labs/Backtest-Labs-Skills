---
name: backtestlabs-robustness-audit
description: Runs a Backtest Labs strategy once with every validation the plan includes, then reads the results into a scorecard. Use when the user asks whether a strategy holds up, is overfit, is robust, would survive live trading or higher costs, or wants the full validation suite. Not for explaining a single validation (reading-backtest-results), choosing parameter values (walk-forward-parameter-selection) or trades made outside Backtest Labs (analyzing-uploaded-trades).
---

# Robustness audit on Backtest Labs

Ten validations on one backtest, read in an order that separates four reasons a backtest can look better than the strategy is: too little data, one good period, the best of many settings, and costs or delays that weren't charged.

## Workflow

1. **Plan and budget.** `get_account` gives the validations the plan includes and the runtime or balance left. The full suite repeats the backtest many times. Before starting, tell the user how many backtests the settings mean, and the `estimate` and `price` from `run_backtest` with `check_only`. Don't work out your own time.
2. **Read the strategy** with `get_strategy`, and its nodes' `tunable_keys` with `get_document_reference`. Walk Forward needs at least one parameter to sweep.
3. **Set the validations** with `references/audit-settings.md`. Start from the strategy's own `validation` section, switch every validation on, and keep the settings it already has. Use the audit defaults only where it has none, and list every change in the report. Save a copy with `create_strategy` as `<name> audit`, or use `update_strategy` when the user wants the audit on the strategy itself.
4. **Run.** Call `run_backtest` with `check_only` true. Fix an `off`, `no_parameter_selected`, `variation_too_narrow` or `spread_too_narrow` validation in the document, and tell the user about the rest. Then start it and call `get_run_status` with `wait_seconds` 60 until it ends. If it was stopped, report the reason.
5. **Read in order** from the `get_results` overview. Read a full section only when a question needs its rows.
   1. Sample: `closed_trades`, `coverage`, `data_sufficiency`, and any score marked `low_confidence`.
   2. Across time: `hold_out`, `rolling_window`, `walk_forward`.
   3. Selection: `parameter_sensitivity`, `overfitting`.
   4. Path: `monte_carlo`, `trade_sequence`.
   5. Frictions: `cost_stress`, `execution_robustness`.
   6. Conditions: `market_regime`.
6. **Read them together** with `references/scorecard-rubric.md`, which lists the pairs that explain each other.
7. **Report** the scorecard: the numbers, the app's score and the question each test leaves open. End with what the tests show together and the skill that answers the largest open question.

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

Quote a score as the app's, with its parts when the user asks why. Give no verdict on whether to trade it and no sizing advice.

## References

- `references/audit-settings.md`: the validation settings for the audit.
- `references/scorecard-rubric.md`: what each test can hide, what it leaves open, and which to read together.
