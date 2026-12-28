# Backtest Labs skills

Skills that teach an AI assistant to use the Backtest Labs MCP server well. Backtest Labs builds and backtests trading strategies on stocks and crypto. A strategy is a graph of indicator, operator and order nodes saved as a JSON document. A backtest runs each ticker on its own, with the costs, slippage and position sizing you set, and reports returns, drawdowns, the trade log, charts and ten validations. A completed backtest can be exported as Pine Script or Python signal code.

The MCP server (https://mcp.backtestlabs.com/mcp) exposes twenty-nine tools: account limits, ticker search, the strategy document reference, strategy create, read and update, the starter strategies, backtest start, status and cancel, results, trades, charts, code export, paper trading start, list, read and stop, the documentation, and the Trade Analyzer tools, which analyze a list of trades made outside Backtest Labs and read its report, trades and charts. The tools already describe themselves. These skills add what a tool list cannot: the order of calls, the defaults to choose when the user does not say, how to recover from a refused save, how to read a trade log or a validation without guessing, and when not to spend a backtest.

## Skills

| Skill | What it does |
|---|---|
| `backtestlabs-backtesting-a-strategy` | A described strategy to a saved document to a completed run to a first summary. Spec card, graph patterns, save-refusal recovery, a starter strategy as a starting point. |
| `backtestlabs-reading-backtest-results` | Review a completed run in a fixed order with a validity gate first, or explain a metric, validation or chart. Routes node and engine questions to the documentation tool. |
| `backtestlabs-trade-log-forensics` | Reads the trade log and the drawdown table to locate where an edge leaks: entries, exits, costs or regime. |
| `backtestlabs-exit-engineering` | Sets stop, target and trailing exits from the trades' own adverse and favorable excursions, builds the exit nodes, re-runs and compares. |
| `backtestlabs-robustness-audit` | Turns on every validation the plan includes, runs once, reads the ten results in a dependency order into a scorecard with no verdict. |
| `backtestlabs-walk-forward-parameter-selection` | Sweeps parameters with Walk Forward and Parameter Sensitivity, picks the plateau rather than the peak, updates the strategy once and re-runs with hold-out. |
| `backtestlabs-porting-and-exporting-code` | Ports a Pine Script or Python strategy into a node graph and back, and exports a completed backtest as Pine Script or Python with a parity check. |
| `backtestlabs-paper-trading-a-strategy` | Starts paper trading a backtested strategy after the plan limit, the price and the lock on the strategy are stated, then reads a session ticker by ticker and sets it beside the strategy's own backtest with the sample size on every figure. |
| `backtestlabs-analyzing-uploaded-trades` | Analyzes a list of trades made elsewhere (a platform's export, a broker statement, pasted trades): sends it as text or as a file, settles the settings the file does not hold, runs the validations and reads the stored upload with a validity gate first. |

## Data the skills send

Every tool call goes to the Backtest Labs MCP server over the user's own OAuth session. The skills send nothing anywhere else: no third-party service, no telemetry. What the server receives is the strategy documents the user asks to build, the trade lists the user asks to analyze, the ids of the user's own backtests, uploads and paper trading sessions, and the tool arguments shown in each skill.

## Using the skills

Install the plugin from the directory of your assistant, connect Backtest Labs when asked, and ask in plain language: "backtest a 20/50 EMA crossover on QQQ 4-hour bars", "why did my strategy lose money in 2022", "export my latest backtest as Pine Script", "analyze the trades in this export and tell me whether they hold up". The matching skill loads on its own. Every backtest a skill starts counts against the plan's monthly backtest runtime or, on Pay-Per-Run, is paid from the balance; the skills check what is left before starting one. On Pay-Per-Run a new trade list and each month of a running paper trading session are paid from the balance too, and the skills state the price first.

## Layout

```
.claude-plugin/plugin.json   manifest for the Claude plugin directory
.mcp.json                    the MCP server, for Claude
plugin.json                  manifest for the ChatGPT and Codex plugin package
mcp.json                     the MCP server, for ChatGPT and Codex
skills/<name>/SKILL.md       one folder per skill, with references/ beside it
```
