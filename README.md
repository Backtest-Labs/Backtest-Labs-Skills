# Backtest Labs skills

Skills for building and testing trading strategies on [Backtest Labs](https://www.backtestlabs.com) with an AI assistant. They work with the Backtest Labs MCP server (https://mcp.backtestlabs.com/mcp) and follow the [Agent Skills](https://agentskills.io) format.

## Skills

| Skill | What it does |
|---|---|
| `backtestlabs-backtesting-a-strategy` | Builds a strategy from a description or a starter strategy and backtests it |
| `backtestlabs-reading-backtest-results` | Reviews a backtest, or explains a metric, validation or chart |
| `backtestlabs-trade-log-forensics` | Finds where a strategy loses its edge |
| `backtestlabs-exit-engineering` | Finds stop, target and trailing stop levels from a strategy's own trades |
| `backtestlabs-robustness-audit` | Runs every validation your plan includes and reads them into a scorecard |
| `backtestlabs-walk-forward-parameter-selection` | Chooses parameter values with Walk Forward and Parameter Sensitivity |
| `backtestlabs-porting-and-exporting-code` | Exports a strategy as Pine Script or Python, and brings an existing script in |
| `backtestlabs-paper-trading-a-strategy` | Starts and reads paper trading, and compares it with the backtest |
| `backtestlabs-analyzing-uploaded-trades` | Analyzes trades made outside Backtest Labs |

## Using the skills

Install the plugin, connect Backtest Labs when asked, and ask in plain language:

- "Backtest a 20/50 EMA crossover on QQQ 4-hour bars"
- "Why did my strategy lose money in 2022"
- "Analyze the trades in this export and tell me whether they hold up"

## Data the skills send

Everything goes to the Backtest Labs MCP server, through your own sign-in, and nowhere else.
