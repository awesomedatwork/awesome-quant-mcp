# awesome-quant-mcp

MCP servers, agent skills and open-source engines for people who build trading and market-data systems with AI agents.

Every entry was checked against the GitHub API on **2026-12-11**: the repository exists, is not archived, and the licence shown is the one GitHub reports. Star counts are from that date.

**Status column.** `read` means the README was read. `ran` means it was installed and used, with notes. Nothing is marked `ran` until it has been.

This is a list of tools. It is not trading advice, and nothing here promises a return.

## Contents

- [MCP servers](#mcp-servers)
- [Agent skills](#agent-skills)
- [Engines an agent can drive](#engines-an-agent-can-drive)
- [Data and analytics libraries](#data-and-analytics-libraries)
- [Left out, and why](#left-out-and-why)
- [Contributing](#contributing)

## MCP servers

| Server | What it gives an agent | Licence | Stars | Status |
|---|---|---|---:|---|
| [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) | Alpaca's official server: trading and market data | MIT | 1,172 | read |
| [QuantConnect/mcp-server](https://github.com/QuantConnect/mcp-server) | QuantConnect's official hosted endpoint | Apache-2.0 | 91 | read |
| [financial-datasets/mcp-server](https://github.com/financial-datasets/mcp-server) | Fundamentals, prices and news from Financial Datasets. Last push 2025-06 | MIT | 2,333 | read |
| [massive-com/mcp_massive](https://github.com/massive-com/mcp_massive) | Massive.com market data API | MIT | 405 | read |
| [stefanoamorelli/sec-edgar-mcp](https://github.com/stefanoamorelli/sec-edgar-mcp) | SEC EDGAR filings and financials | AGPL-3.0 | 395 | read |
| [stefanoamorelli/fred-mcp-server](https://github.com/stefanoamorelli/fred-mcp-server) | FRED economic time series | AGPL-3.0 | 135 | read |
| [lazy-dinosaur/ccxt-mcp](https://github.com/lazy-dinosaur/ccxt-mcp) | Crypto exchange access through CCXT | MIT | 95 | read |
| [wshobson/maverick-mcp](https://github.com/wshobson/maverick-mcp) | Stock analysis and backtests. Uses unofficial Yahoo data access | MIT | 744 | read |
| [ClickHouse/mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse) | SQL over ClickHouse, for tick and bar stores | Apache-2.0 | 927 | read |
| [motherduckdb/mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck) | DuckDB and MotherDuck analytics | MIT | 547 | read |

## Agent skills

| Collection | What is in it | Licence | Stars | Status |
|---|---|---|---:|---|
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | Market-analysis skills; the repo labels itself educational | MIT | 10,587 | read |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Science and data-analysis skills | MIT | 60,250 | read |
| [obra/superpowers](https://github.com/obra/superpowers) | Skills framework and development method | MIT | 336,238 | read |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Engineering skills for coding agents | MIT | 124,127 | read |
| [wshobson/agents](https://github.com/wshobson/agents) | Plugins, agents and skills for several CLIs | MIT | 43,448 | read |
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic's public skills repository | see repo | 206,968 | read |
| [openai/skills](https://github.com/openai/skills) | Codex skills catalogue | see repo | 29,442 | read |

## Engines an agent can drive

Open-source backtesting and execution engines with a CLI or Python API an agent can call.

| Engine | What it is | Licence | Stars | Status |
|---|---|---|---:|---|
| [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | Crypto bot with backtesting and optimisation | GPL-3.0 | 57,830 | read |
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | Event-driven engine with a Rust core | LGPL-3.0 | 32,207 | read |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | Multi-asset engine, Python and C# | Apache-2.0 | 22,975 | read |
| [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) | Market-making bot framework | Apache-2.0 | 21,700 | read |
| [vnpy/vnpy](https://github.com/vnpy/vnpy) | Python quant trading platform | MIT | 46,709 | read |
| [jesse-ai/jesse](https://github.com/jesse-ai/jesse) | Crypto strategy research and bot | MIT | 8,896 | read |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | Small strategy backtester | AGPL-3.0 | 9,390 | read |
| [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest) | High-frequency and market-making backtester | MIT | 5,217 | read |
| [pmorissette/bt](https://github.com/pmorissette/bt) | Composable portfolio backtesting | MIT | 3,054 | read |
| [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | Vectorised strategy research | see repo | 10,121 | read |

## Data and analytics libraries

| Library | What it does | Licence | Stars | Status |
|---|---|---|---:|---|
| [ccxt/ccxt](https://github.com/ccxt/ccxt) | One API for 100+ crypto exchanges | MIT | 45,189 | read |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Machine-learning quant research platform | MIT | 50,991 | read |
| [akfamily/akshare](https://github.com/akfamily/akshare) | Chinese and global financial data | MIT | 23,676 | read |
| [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) | Python wrapper for TA-Lib indicators | BSD-2-Clause | 12,514 | read |
| [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) | Performance and risk reports | Apache-2.0 | 8,003 | read |
| [PyPortfolio/PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) | Efficient frontier, Black-Litterman, HRP | MIT | 6,223 | read |
| [dcajasn/Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | Portfolio optimisation | BSD-3-Clause | 4,659 | read |
| [Ichinga-Samuel/aiomql](https://github.com/Ichinga-Samuel/aiomql) | Async MetaTrader 5 library for Python | MIT | 155 | read |

## Left out, and why

- Archived repositories.
- Repositories with no licence, unless noted as "see repo".
- Anything that ships keys, gets around a paid service's terms, or promises profit.
- `mementum/backtrader` and `quantopian/pyfolio`: well known, but no push since 2024 and 2023.

## Contributing

Open a pull request with one entry per line in the right table. Include the licence as GitHub reports it. No affiliate or referral links.

## Licence

The list is released under CC BY 4.0. Each linked project keeps its own licence.
