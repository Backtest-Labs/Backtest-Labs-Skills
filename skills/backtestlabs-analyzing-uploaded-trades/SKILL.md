---
name: backtestlabs-analyzing-uploaded-trades
description: Analyzes a list of trades made outside Backtest Labs (another platform's backtest export, a broker statement, a spreadsheet of trades, or bare P&L values) with the Trade Analyzer tools. Sends the list as text or as a file, settles with the user the settings the file does not hold, runs the analysis and the plan's validations, and reads the stored upload into a review. Use when the user has a trade file, export, statement or pasted trades and asks to analyze, check, validate or stress it, asks whether results from another platform or from live trading hold up, or asks about an upload already stored. Not for a strategy built and run on Backtest Labs (backtesting-a-strategy, reading-backtest-results) or for diagnosing where the trades lose (trade-log-forensics).
---

# Analyzing uploaded trades on Backtest Labs

An upload is a trade list read from a file or from text, placed on an equity curve and stored in the account with its report. Seven tools work on it: `create_upload_address` and `analyze_trades` make one with the plan's validations, `validate_upload` runs those again with other settings, and `list_uploads`, `get_upload_results`, `get_upload_trades` and `get_upload_chart` read it. Every answer that holds results (the overview, a section, the trades, a chart page) carries a `units` legend defining each value name; read it before interpreting a number. Percentages are percent, money is in the upload's currency, and a null value has its reason under `reasons` (a code, defined under `reason_codes`) or `notes`. The trades are the user's own: nothing is simulated from a strategy, and a figure the file cannot support is null, not estimated.

## Workflow

1. **Get the list in, unchanged.** Text the user pasted, or a text file read whole: pass it to `analyze_trades` as `trades`, header row included; the upload is then named `Pasted trades`. Never retype, reorder, trim, summarize or reformat rows; the format is detected from the content and a changed file reads as another format or not at all. A file on disk when there is a shell (always for a workbook or an HTML statement): call `create_upload_address` with the file's name, send the file with the `curl` line in the answer (an HTTP PUT whose body is the file, within 15 minutes; one file per address), then pass `file_id` to every `analyze_trades` call for it. The upload keeps the file's name, and the file is held until an analysis of it is stored, an hour at most. With no shell to send a file from, say so and ask for the trades as text or as a CSV export.
2. **Check before running.** Call `analyze_trades` with `check_only` true. Read `import`: `format_name` (what the list was read as), `symbols` (each file symbol and the ticker it was matched to; a file that names no symbol lists one whose `file_symbol` is `""`), and every entry of `parameters` with its `state` and `source`. `needed` lists what must be given before anything runs. `price` is what analyzing the file costs on Pay-Per-Run, null on every other plan: tell the user one above zero before running. A list refused as unreadable is answered with the reason; `read_docs` page `trade-analyzer-formats` lists the exports that are read and how each is exported. Once nothing is needed, `import.confirmation` shows the list as read (trade counts, first and last time, starting capital, net P&L): when its `left_out_rows` is above 0, tell the user how many rows could not be read as a trade and were left out.
3. **Settle the settings with the user.** Ask for each needed value; never guess one. Show the values whose `source` is `estimate` or `default`, which the file did not state, and let the user correct them: starting capital sets every percentage, the time zone and the interval set which bars each trade is valued on. A symbol matched to the wrong ticker, or to none when the user knows it, is corrected in `parameters.symbols`, keyed by the file symbol (`{"": "SPY"}` for a file that names none, after asking which ticker it traded); `search_tickers` gives the ticker as Backtest Labs stores it. When `import.missing_for_validations` says costs are missing and the user wants every validation, ask what commission or slippage the trades paid; never invent one. Then check again with the settled `parameters`: a setting can turn needed once another is settled (the interval, once a symbol is matched to a ticker). Repeat until `needed` is empty. `references/parameters.md` has each key, its values and when it is needed.
4. **Run.** `analyze_trades` with the same list and the settled `parameters`, without `check_only`. When nothing is needed it runs Monte Carlo and Trade Sequence, stores the upload and answers `upload_id` and the overview. A file sent to an address is deleted once the upload is stored. Where the plan has a number of uploads a day (`get_account`), a new file counts toward it and the same file analyzed again that day counts once.
5. **Validity gate** from the overview, before any figure:
   - `validity.placement_problem`: trades with no times, or a closed trade with no exit time, cannot be placed on a curve. Such an upload has its trade count, return and drawdown in trade order, Monte Carlo and Trade Sequence, and nothing dated.
   - `validity.basis`: `bars` means every trade was valued on price data through its life; `closed_trades` means each was booked at its exit, so a fall inside an open trade is unseen in the drawdown; `mixed` is both.
   - `validity.scoring`: the grid the Sharpe ratio and volatility are measured on, bars at the upload's interval or days.
   - `validity.coverage` per symbol (how many of its trades were valued on price data and why the rest were not) and `validity.warnings`.
6. **Headline** from the overview: net profit, total return, max drawdown, Sharpe ratio, win rate, profit factor, closed trades and, for a file that trades one symbol matched to a ticker, that symbol's buy and hold over the same period.
7. **Validations.** On a paid plan `analyze_trades` already ran Hold-Out, Rolling Window, Market Regime and Cost Stress with the form's starting values. When its `validations_failure` is not null they could not run: call `validate_upload`, which runs all four in one call. Call it too when the user asks for another split or window count: `hold_out_split` (the in-sample share, or the first out-of-sample day), `rolling_windows` and `window_mode`. The overview's `validations` then holds each one's score, or its refusal with a reason code: Market Regime runs per symbol matched to a ticker, Cost Stress needs costs in the file or a commission or slippage setting above zero. Read a validation's rows with `get_upload_results` and its `section` when the question needs them. `references/reading-an-upload.md` says how each score and section reads.
8. **Sections and charts as the question needs.** Sections: `equity`, `drawdowns`, `returns`, `calendar` (one year per call), `trade_distribution`, `exposure`. `get_upload_chart` with the upload alone lists the pages and chart ids; prefer `visuals` false, which returns the plotted series as text. Each image costs about 1,250 to 1,600 tokens and a page returns up to four.
9. **Report** with the template. `read_docs` page `trade-analyzer-report` is the reference for what each figure and chart is.

## An upload already stored

`list_uploads` lists the uploads the plan keeps, newest first, with `uploads_kept`; storing a new upload deletes the oldest past that number. Start at step 5 with `get_upload_results` and the upload id. Changing a setting means analyzing the list again from step 1, which stores a new upload; `validate_upload` with another split or window count replaces the validations of the same upload.

## Traps

- **A backtest export against live trades.** The analysis reads the trades as given. Results exported from another platform's backtest carry that platform's fill and cost assumptions; say which kind of list this is when the user has said, and do not call an upload a backtest.
- **Starting capital that was estimated.** With `source` `estimate` or `default`, every percentage, the drawdown and the validations' equity paths rest on a number the file did not state. Confirm it before reading a return.
- **Sizing decides what Monte Carlo and Trade Sequence shuffle.** `sizing` `fixed` keeps each trade's money P&L; `percent_of_equity` scales it with the balance of the path it lands in. Read `upload.sizing.source` to see whose choice it was.
- **A score is the app's summary, not a verdict.** A score has a `total` from 0 to 100 made of weighted `parts`, `checks` that a pass also needs, a `state` (pass, warning, fail, or info when it cannot be scored) and `low_confidence` when the trades are too few. Report the parts and the state; a high total with a failed check is not a pass, and `low_confidence` qualifies everything.
- **Monte Carlo and Trade Sequence are drawn anew by each analysis.** Two uploads of one list differ slightly in those figures; the trades and the results do not.
- **Sharpe ratios differ between platforms.** This one uses one return per bar at the upload's interval when the trades are valued on price data and one per day otherwise (`validity.scoring`); it will not match the source platform's. It is the equity's return less the risk-free rate, so a list whose return on the starting capital is under that rate has a negative Sharpe ratio while its net profit is positive.
- **Buy and hold exists for one symbol.** A file that trades several symbols has no buy and hold line and no excess return; Market Regime still runs per symbol.
- **Costs the file does not hold.** With no costs in the file and no commission or slippage set above zero, Cost Stress has nothing to multiply and is refused. `import.missing_for_validations` says what the validations lack before the run: costs, and the symbols with no ticker.
- **Hold-Out here splits the trades, it does not re-run a strategy.** Each period's figures come from the file's trades in it, from the same starting capital, so they are not comparable with a Hold-Out of a Backtest Labs backtest, which runs the strategy again on each period.

## Hand-off map

| What the upload shows | Skill to run next |
|---|---|
| The user asks where the losses come from, entries against exits, or which trades made a drawdown | trade-log-forensics, on the upload |
| The user wants the rules behind the trades tested on Backtest Labs data | backtesting-a-strategy |
| One figure or chart needs explaining | `read_docs` page `trade-analyzer-report`, then the section |

## Report template

```
Upload: <file name>, read as <format>; <n> closed trades (<long>/<short>), <open> open, <first> to <last>, <currency>
Settings: starting capital <x> (<source>), interval <x>, time zone <x>, sizing <x> (<source>); <symbols with tickers>
Validity: basis <bars/closed_trades/mixed>; scored on <grid>; coverage <covered/lots per symbol>; <warnings or "no warnings">
Headline: return <x>% (buy and hold <y>% or "no buy and hold: <reason>"); max drawdown <x>%; Sharpe <x>; win rate <x>%; profit factor <x>
Monte Carlo: <state>, total <x>; <parts>; <low confidence?>
Trade Sequence: <state>, total <x>; <parts and checks>
Hold-Out / Rolling Window / Market Regime / Cost Stress: <state and total each, or "not run: <reason>">
How to read it: <two or three sentences on what these numbers do and do not establish>
Open questions: <what a setting the user could not confirm leaves open; what a next skill would answer>
```

Report what the numbers show and how to read them. No verdict on whether to trade it and no advice on size or capital.

## References

- `references/parameters.md`: every `parameters` key, its values, its sources and when it is needed.
- `references/reading-an-upload.md`: the overview's blocks, each validation's score parts and checks, and the sections.
