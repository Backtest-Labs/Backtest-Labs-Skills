---
name: backtestlabs-porting-and-exporting-code
description: Exports a completed Backtest Labs backtest as Pine Script or Python, and turns the user's own Pine Script or Python strategy into a Backtest Labs strategy and checks that the two match. Use when the user asks for Pine Script, a TradingView indicator or alert, or Python code, wants to run a strategy outside Backtest Labs, or wants to bring an existing script in. Not for building a strategy from a description (backtesting-a-strategy).
---

# Porting and exporting code on Backtest Labs

Going out, `export_code` writes the strategy's signal logic, so never write it by hand. Coming in, a script's indicators and conditions become nodes, and exporting the result shows what the port changed.

## Exporting

1. **Check it can be exported.** `get_account` says whether the plan includes `code_export`. The run must be a completed backtest (`list_runs`). If a node can't be exported, relay the reason the tool gives and stop.
2. **Call** `export_code` with the `language`. Set `include_formatter` for Python when the user has to shape their own data. The answer is a JSON header, then each file's text in the order the header lists them. If a client joins the files, split them by the header's `characters`.
3. **Describe the data** from the README: interval, session, how bars are built and price adjustment.
4. **Give the files unchanged**, each in its own code block under its file name. If you have to cut one, say what is missing.
5. **Pass on the README's notes.** Signals fire on the bar that meets the condition, and the order goes on the next bar. There are more signals than backtest trades, because the engine skips signals it can't act on. Indicators need the warm-up it states. The Pine file is an indicator with alerts, not a TradingView strategy, and the chart has to match the run's settings.
6. **If the user means to trade it,** read `cost_stress`, `execution_robustness` and the capacity figures in `trade_analysis`, and say what each means for running the signals live. paper-trading-a-strategy runs it on live prices first.

## Porting a script in

1. **Read the script.** List its data and timeframes, indicators, entry and exit conditions, sizing, stops and targets, and anything it keeps between bars.
2. **Map it to nodes** with `references/node-mapping.md`, and take the fields from `get_document_reference`. List what has no node, and tell the user before building.
3. **Build and run it** with backtesting-a-strategy, using the script's own timeframe, costs and sizing.
4. **Export it back** in the script's language and compare: indicator settings and sources, each condition and its strictness, the bar a signal fires on, and the exits. `references/pine-and-parity.md` has the known differences.
5. **Report** the mapping, the differences and their effect, and the backtest's headline.

## Report template

```
Direction: <export | port>
Run: <strategy>, <ticker>, <interval>, <period>
Files: <name (characters)> ...                          (export)
Mapping: <script element> -> <node type> {<fields>} ...  (port)
Divergences: <construct>: <what the port does instead, effect on signals>
Parity: <what matched when exported back and what did not>
Readiness (if asked): cost stress breakeven <x>x; average delayed Sharpe <x> vs baseline <x>; capacity p95 <x>% of daily volume; warm-up <n bars>
How to read it: <two sentences>
```

Report what the code does and where it differs. Give no verdict on whether to trade it.

## References

- `references/pine-and-parity.md`: known differences between the engine, TA-Lib and Pine, and why signal counts differ.
- `references/node-mapping.md`: Pine and TA-Lib calls to nodes, and what has no node.
