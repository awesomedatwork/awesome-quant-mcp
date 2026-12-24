<div align="center">

<a href="https://github.com/awesomedatwork/awesome-quant-mcp">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="Awesome Quant MCP: MCP servers, agent skills and open-source engines for quant work with AI agents. Every entry checked." src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Stars](https://img.shields.io/github/stars/awesomedatwork/awesome-quant-mcp?style=flat-square&logo=github&color=0F9488)](https://github.com/awesomedatwork/awesome-quant-mcp/stargazers)
[![Entries](https://img.shields.io/badge/entries-35-0F9488?style=flat-square)](#-mcp-servers)
[![Checked](https://img.shields.io/badge/checked-2026--12--11-0F9488?style=flat-square)](#-how-entries-are-checked)
[![Ran](https://img.shields.io/badge/ran_by_hand-0_of_35-57606A?style=flat-square)](#-how-entries-are-checked)
[![License](https://img.shields.io/badge/license-CC_BY_4.0-1F2328?style=flat-square)](LICENSE)

[![Follow @AwesomeDatWork](https://img.shields.io/badge/Follow-@AwesomeDatWork-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=AwesomeDatWork)

**[🔌 MCP servers](#-mcp-servers)** &nbsp;·&nbsp;
**[🧠 Skills](#-agent-skills)** &nbsp;·&nbsp;
**[⚙️ Engines](#️-engines-an-agent-can-drive)** &nbsp;·&nbsp;
**[📊 Data](#-data-and-analytics-libraries)** &nbsp;·&nbsp;
**[🚫 Left out](#-left-out-and-why)**

<sub>⭐ If this saves you an evening of searching, star it so the next engineer finds it.</sub>

</div>

---

## ⚡ What is this?

One page of open-source building blocks for people who run trading and market-data work through AI agents such as Claude Code or Codex.

- 🔌 **10 MCP servers** that give an agent market data, filings, broker access or a fast SQL store
- 🧠 **7 skill collections** an agent can load for analysis and engineering work
- ⚙️ **10 engines** for backtesting and execution, each with a CLI or Python API an agent can call
- 📊 **8 data and analytics libraries** for prices, indicators, risk and portfolio maths
- 🧾 **Every entry checked**: the repository exists, is not archived, and the licence is the one GitHub reports

> [!NOTE]
> This is a list of tools. It is not trading advice, and nothing here promises a return. See [DISCLAIMER.md](DISCLAIMER.md).

[![Ask Claude](https://img.shields.io/badge/Ask_Claude_which_ones_fit_my_stack-→-0F9488?style=for-the-badge)](https://claude.ai/new?q=I%20found%20the%20GitHub%20repo%20https%3A%2F%2Fgithub.com%2Fawesomedatwork%2Fawesome-quant-mcp%20.%20Read%20its%20README%2C%20then%20ask%20me%203%20short%20questions%2C%20one%20at%20a%20time%3A%20which%20markets%20I%20work%20on%2C%20which%20broker%20or%20exchange%20I%20use%2C%20and%20my%20coding%20level.%20Then%20recommend%20the%20smallest%20set%20of%20MCP%20servers%2C%20skills%20and%20engines%20from%20the%20list%20for%20my%20case%2C%20with%20the%20licence%20of%20each%20and%20what%20to%20test%20on%20a%20paper%20account%20first.)

---

## 🧭 Start here: pick your path

| I want to… | Start with | Then |
|---|---|---|
| 📈 **Let an agent read market data** | [MCP servers](#-mcp-servers) | [Data libraries](#-data-and-analytics-libraries) |
| 🧪 **Backtest an idea with an agent** | [Engines](#️-engines-an-agent-can-drive) | [quantstats](https://github.com/ranaroussi/quantstats) for the report |
| 🏦 **Connect an agent to a broker** | [alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) on a paper account | [ccxt-mcp](https://github.com/lazy-dinosaur/ccxt-mcp) for crypto |
| 🗄️ **Query my own tick or bar store** | [mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse) | [mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck) |
| 🧠 **Give my agent better habits** | [Agent skills](#-agent-skills) | |

---

## 🗺️ How the pieces fit

```mermaid
flowchart LR
    A[AI agent<br/>Claude Code · Codex] --> B[🧠 Skills<br/>how to work]
    A --> C[🔌 MCP servers<br/>what it can reach]
    C --> D[📊 Market data<br/>filings · macro]
    C --> E[🗄️ Your store<br/>ClickHouse · DuckDB]
    C --> F[🏦 Broker or exchange<br/>paper first]
    A --> G[⚙️ Engines<br/>backtest · execute]
    G --> H[🧾 Report<br/>risk and performance]
```

---

## 🧾 How entries are checked

| Status | Meaning |
|---|---|
| `read` | The README was read, and the GitHub API confirmed the repository exists, is not archived, and carries the licence shown. |
| `ran` | It was installed and used by hand. The entry links to notes on what happened. |

All 35 entries are `read` as of **2026-12-11**. None is `ran` yet. Star counts are from the same date and will drift.

---

## 🔌 MCP servers

| Server | What it gives an agent | Licence | Stars | Status |
|---|---|---|---:|---|
| [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) | Alpaca's official server: trading and market data | MIT | 1,172 | `read` |
| [QuantConnect/mcp-server](https://github.com/QuantConnect/mcp-server) | QuantConnect's official hosted endpoint | Apache-2.0 | 91 | `read` |
| [financial-datasets/mcp-server](https://github.com/financial-datasets/mcp-server) | Fundamentals, prices and news from Financial Datasets. Last push 2025-06 | MIT | 2,333 | `read` |
| [massive-com/mcp_massive](https://github.com/massive-com/mcp_massive) | Massive.com market data API | MIT | 405 | `read` |
| [stefanoamorelli/sec-edgar-mcp](https://github.com/stefanoamorelli/sec-edgar-mcp) | SEC EDGAR filings and financials | AGPL-3.0 | 395 | `read` |
| [stefanoamorelli/fred-mcp-server](https://github.com/stefanoamorelli/fred-mcp-server) | FRED economic time series | AGPL-3.0 | 135 | `read` |
| [lazy-dinosaur/ccxt-mcp](https://github.com/lazy-dinosaur/ccxt-mcp) | Crypto exchange access through CCXT | MIT | 95 | `read` |
| [wshobson/maverick-mcp](https://github.com/wshobson/maverick-mcp) | Stock analysis and backtests. Uses unofficial Yahoo data access | MIT | 744 | `read` |
| [ClickHouse/mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse) | SQL over ClickHouse, for tick and bar stores | Apache-2.0 | 927 | `read` |
| [motherduckdb/mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck) | DuckDB and MotherDuck analytics | MIT | 547 | `read` |
| [na77tech-creator/aikstockdata](https://github.com/na77tech-creator/aikstockdata) | Keyless remote MCP server for Korean stock settled closes (KOSPI/KOSDAQ/KONEX), DART filing receipt times, and financials | MIT | 6 | `read` |

## 🧠 Agent skills

| Collection | What is in it | Licence | Stars | Status |
|---|---|---|---:|---|
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | Market-analysis skills; the repo labels itself educational | MIT | 10,587 | `read` |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Science and data-analysis skills | MIT | 60,250 | `read` |
| [obra/superpowers](https://github.com/obra/superpowers) | Skills framework and development method | MIT | 336,238 | `read` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Engineering skills for coding agents | MIT | 124,127 | `read` |
| [wshobson/agents](https://github.com/wshobson/agents) | Plugins, agents and skills for several CLIs | MIT | 43,448 | `read` |
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic's public skills repository | see repo | 206,968 | `read` |
| [openai/skills](https://github.com/openai/skills) | Codex skills catalogue | see repo | 29,442 | `read` |

## ⚙️ Engines an agent can drive

Open-source backtesting and execution engines with a CLI or Python API an agent can call.

| Engine | What it is | Licence | Stars | Status |
|---|---|---|---:|---|
| [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | Crypto bot with backtesting and optimisation | GPL-3.0 | 57,830 | `read` |
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | Event-driven engine with a Rust core | LGPL-3.0 | 32,207 | `read` |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | Multi-asset engine, Python and C# | Apache-2.0 | 22,975 | `read` |
| [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) | Market-making bot framework | Apache-2.0 | 21,700 | `read` |
| [vnpy/vnpy](https://github.com/vnpy/vnpy) | Python quant trading platform | MIT | 46,709 | `read` |
| [jesse-ai/jesse](https://github.com/jesse-ai/jesse) | Crypto strategy research and bot | MIT | 8,896 | `read` |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | Small strategy backtester | AGPL-3.0 | 9,390 | `read` |
| [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest) | High-frequency and market-making backtester | MIT | 5,217 | `read` |
| [pmorissette/bt](https://github.com/pmorissette/bt) | Composable portfolio backtesting | MIT | 3,054 | `read` |
| [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | Vectorised strategy research | see repo | 10,121 | `read` |

## 📊 Data and analytics libraries

| Library | What it does | Licence | Stars | Status |
|---|---|---|---:|---|
| [ccxt/ccxt](https://github.com/ccxt/ccxt) | One API for 100+ crypto exchanges | MIT | 45,189 | `read` |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Machine-learning quant research platform | MIT | 50,991 | `read` |
| [akfamily/akshare](https://github.com/akfamily/akshare) | Chinese and global financial data | MIT | 23,676 | `read` |
| [TA-Lib/ta-lib-python](https://github.com/TA-Lib/ta-lib-python) | Python wrapper for TA-Lib indicators | BSD-2-Clause | 12,514 | `read` |
| [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) | Performance and risk reports | Apache-2.0 | 8,003 | `read` |
| [PyPortfolio/PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) | Efficient frontier, Black-Litterman, HRP | MIT | 6,223 | `read` |
| [dcajasn/Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | Portfolio optimisation | BSD-3-Clause | 4,659 | `read` |
| [Ichinga-Samuel/aiomql](https://github.com/Ichinga-Samuel/aiomql) | Async MetaTrader 5 library for Python | MIT | 155 | `read` |

---

## 🚫 Left out, and why

- Archived repositories.
- Repositories with no licence, unless marked "see repo".
- Anything that ships keys, gets around a paid service's terms, or promises profit.
- `mementum/backtrader` and `quantopian/pyfolio`: well known, but no push since 2024 and 2023.

## 👤 Who maintains this

<a href="https://x.com/AwesomeDatWork"><img src="assets/avatar-round.png" alt="dat, @AwesomeDatWork" width="96" align="left"></a>

**dat** · [@AwesomeDatWork](https://x.com/AwesomeDatWork) · [YouTube](https://www.youtube.com/@AwesomeDatWork)

Engineer. Systematic infrastructure in quant and AI.
I list what I read, mark what I ran, and post the results, good or bad.

<br clear="left"/>

## 🙌 Contribute

Found a server, a skill set or a mistake? See [CONTRIBUTING.md](CONTRIBUTING.md). One entry per pull request, with the licence as GitHub reports it. No affiliate or referral links.

## ⚖️ Licence and disclaimer

The list is released under [CC BY 4.0](LICENSE). Share it and remix it with credit to **@AwesomeDatWork** and a link back. Each linked project keeps its own licence. **Nothing here is financial advice.** See [DISCLAIMER.md](DISCLAIMER.md).

<sub>Independent community list. Not affiliated with or endorsed by Anthropic, OpenAI or any project listed.</sub>

---

<div align="center">

[![Follow @AwesomeDatWork](https://img.shields.io/badge/Follow-@AwesomeDatWork-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=AwesomeDatWork) [![Star](https://img.shields.io/github/stars/awesomedatwork/awesome-quant-mcp?style=flat-square&label=Star&logo=github)](https://github.com/awesomedatwork/awesome-quant-mcp)

<sub>Made by <a href="https://x.com/AwesomeDatWork">@AwesomeDatWork</a> · tools only, not financial advice</sub>

</div>
