---
name: backtestlabs-analyzing-uploaded-trades
description: Analyzes trades made outside Backtest Labs (another platform's backtest export, a broker statement, a spreadsheet, or bare P&L values) with the Trade Analyzer tools, and reviews the stored result. Use when the user has a trade file or pasted trades to analyze, check, validate or stress, asks whether results from another platform or live trading hold up, or asks about a stored upload. Not for a strategy built on Backtest Labs (backtesting-a-strategy, reading-backtest-results) or for finding where the trades lose (trade-log-forensics).
---

# Analyzing uploaded trades on Backtest Labs

The Trade Analyzer reads a trade list, places it on an equity curve and stores the result as an upload. `units` in each answer defines its values, and `reasons` or `notes` says why one is null. The trades are the user's own. Nothing is simulated from a strategy.

## Workflow

1. **Send the list unchanged.** Pass pasted text or a text file to `analyze_trades` as `trades`, header row included. Don't reorder, trim or reformat it, because the format is detected from the content. For a workbook, an HTML statement or a long file, use `create_upload_address`, send the file with the `curl` line it gives, and pass `file_id`. Without a shell, ask for the trades as text or CSV.
2. **Check first** with `check_only` true. Read the format, the symbols with their matched tickers, each setting's `state` and `source`, and what is `needed`. Tell the user the `price` when there is one, and how many rows were left out when `left_out_rows` is above 0. If the list can't be read, `read_docs` page `trade-analyzer-formats` shows the formats that can.
3. **Settle the settings with the user.** Ask for each needed value, never guess one. Show the ones marked `estimate` or `default`, starting capital above all, since every percentage rests on it. Correct a wrong ticker in `parameters.symbols`. If costs are missing and the user wants Cost Stress, ask what they paid. Check again until nothing is needed. `references/parameters.md` has every setting.
4. **Run** `analyze_trades` again with the same list and settings, without `check_only`. It stores the upload and answers `upload_id` and the overview.
5. **Check it is valid** before quoting a figure.
   - `validity.placement_problem`: the trades have no usable times, so only trade order results exist.
   - `validity.basis`: `bars` means the trades were valued on price data. `closed_trades` means they were booked at their exits, so losses inside an open trade don't show in the drawdown. `mixed` is both.
   - `validity.scoring`: whether Sharpe and volatility are measured on bars or days.
   - `validity.coverage` and `validity.warnings`: which trades had no price data, and why.
6. **Headline:** net profit, total return, max drawdown, Sharpe, win rate, profit factor, closed trades, and buy and hold when the file trades one matched symbol.
7. **Validations.** On a paid plan Hold-Out, Rolling Window, Market Regime and Cost Stress have already run. Call `validate_upload` when `validations_failure` is set, or to change the split or the windows. `references/reading-an-upload.md` explains each score.
8. **Sections and charts** as the question needs, with `get_upload_results` and `get_upload_chart`. Prefer `visuals` false, which returns the data as text.
9. **Report** with the template below. `read_docs` page `trade-analyzer-report` explains each figure and chart.

## An upload already stored

Find it with `list_uploads` and start at step 5. To change a setting, analyze the list again, which stores a new upload. Storing one deletes the oldest past the plan's limit.

## Traps

- **Another platform's backtest** carries that platform's fills and costs. Say which kind of list it is when the user has told you.
- **Estimated starting capital** sits under every percentage. Confirm it before quoting a return.
- **Sizing.** `fixed` keeps each trade's money P&L. `percent_of_equity` scales it with the balance, which changes Monte Carlo and Trade Sequence.
- **Scores** are the app's summary. Report the state and its parts. A high total with a failed check is not a pass, and `low_confidence` means too few trades.
- **Monte Carlo and Trade Sequence** are random draws, so two uploads of one list differ slightly.
- **Sharpe** won't match the source platform's. This one is per bar or per day (`validity.scoring`) and net of the risk-free rate, so it can be negative on a small profit.
- **Buy and hold** exists only for a file with one symbol.
- **Cost Stress** needs costs in the file, or a commission or slippage above zero.
- **Hold-Out** splits the trades and doesn't re-run a strategy, so don't compare it with a backtest's Hold-Out.

## Hand-off map

| What the upload shows | Skill to run next |
|---|---|
| The user asks where the losses come from | trade-log-forensics, on the upload |
| The user wants the rules tested on Backtest Labs data | backtesting-a-strategy |
| One figure or chart needs explaining | `read_docs` page `trade-analyzer-report` |

## Report template

```
Upload: <file name>, read as <format>; <n> closed trades (<long>/<short>), <open> open, <first> to <last>, <currency>
Settings: starting capital <x> (<source>), interval <x>, time zone <x>, sizing <x> (<source>); <symbols with tickers>
Validity: basis <bars/closed_trades/mixed>; scored on <bars or days>; coverage <per symbol>; <warnings or "no warnings">
Headline: return <x>% (buy and hold <y>% or "no buy and hold: <reason>"); max drawdown <x>%; Sharpe <x>; win rate <x>%; profit factor <x>
Monte Carlo: <state>, total <x>; <parts>; <low confidence?>
Trade Sequence: <state>, total <x>; <parts and checks>
Hold-Out / Rolling Window / Market Regime / Cost Stress: <state and total each, or "not run: <reason>">
How to read it: <two or three sentences on what these numbers do and do not show>
Open questions: <settings the user could not confirm; what a next skill would answer>
```

Report what the numbers show. Give no verdict on whether to trade it and no sizing advice.

## References

- `references/parameters.md`: every setting, its values and when it is needed.
- `references/reading-an-upload.md`: the overview, the scores and the sections.
