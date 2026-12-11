> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# AIC Multi-Agent Simulated Trading System

This project is a multi-agent system for A-share research and simulated trading. It supports both single-target research decisions and Top-Down multi-target stock selection, forming a complete closed loop through analysts, research debate, risk review, portfolio planning, and a simulated broker.

The project currently implements a LangChain/LangGraph workflow, offline decision mode, optional OpenAI-compatible models, deterministic synthetic market data, multi-source market data, dynamic stock pools, stock pool snapshot replay, simulated fills, benchmark comparison, memory backfill, and a browser workbench. It is no longer a starter that still needs to be completed.

## Core Pipeline

```text
浏览器 / HTTP API
  -> MarketEnv
  -> TradingBacktestEngine
  -> TradingAgentsGraph
     -> 单标：分析师 -> 研究辩论 -> 风险委员会 -> 组合经理
     -> 多标：市场状态 -> 行业 -> 个股 -> 辩论排序 -> 组合规划 -> 分配
  -> 再平衡订单规划
  -> SimulatedBroker
  -> 状态、报告、记忆与前端展示
```

Architecture boundaries, implemented interfaces, and data flows are documented in [Architecture Boundaries and Data Flow](docs/架构边界与数据流.md). Full environment setup, testing, snapshot replay, and team collaboration steps are in [Reproduction and Collaboration Guide](docs/复现与协作指南.md).

## Environment Installation

Python 3.11 is required. Run the following commands in PowerShell from the project root:

```powershell
uv venv .venv --python 3.11
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
Copy-Item .env.example .env
```

`.env` is only for local secrets and model configuration. It is ignored by Git and must not be committed.

## Startup

```powershell
.\.venv\Scripts\python.exe app.py
```

Open `http://127.0.0.1:8011/` in a browser. The static resource and `/api/state` access logs shown in the terminal are normal requests. When stopping the service with `Ctrl+C`, a `KeyboardInterrupt` means manual termination, not a business failure.

By default, you can use `synthetic` data and `offline` Agent mode to run a keyless demo. To use an online LLM, configure an OpenAI-compatible endpoint in the local `.env`. The LLM only generates research and trading intent; final cash, positions, fees, slippage, and round-lot constraints are still enforced by `SimulatedBroker`.

## Data Sources

- `synthetic`: deterministic offline market data, suitable for development and regression testing.
- `csv`: reads local OHLCV files under `data/`.
- `akshare`: A-share historical market data, real-time quotes, and dynamic stock pools.
- `tushare`: A-share historical market data; requires a local `TUSHARE_TOKEN`.
- `yfinance`: US stock and ETF market data.

For Chinese securities codes, `000001` means Ping An Bank; `000001.SH` or `sh000001` means the Shanghai Composite Index. A-share historical prices default to forward-adjusted `qfq`; real-time quotes are unadjusted prices.

## LLM Configuration

Example local `.env`:

```env
OPENAI_API_KEY=your-key
OPENAI_BASE_URL=https://api.deepseek.com
OPENAI_MODEL=deepseek-chat
OPENAI_DEEP_MODEL=deepseek-reasoner
TRADING_AGENT_MODE=auto
```

Do not put real keys in the README, source code, test results, or competition materials.

## Validation

```powershell
.\.venv\Scripts\python.exe -X utf8 -B scripts\check_assignment.py --strict
.\.venv\Scripts\python.exe -X utf8 -B -m unittest discover -s tests -v
```

Specialized tests for architecture modules:

```powershell
.\.venv\Scripts\python.exe -X utf8 -B -m unittest tests.test_architecture_parity tests.test_architecture tests.test_engine_injection tests.test_universe_snapshot tests.test_rebalance -v
```

## Main Directories

```text
agents/                  LangGraph 工作流、角色 Agent、记忆与 Top-Down 选股
core/schemas.py          跨模块领域模型与回测配置
core/contracts.py        Graph、行情和股票池的运行时协议
data/providers.py        synthetic/CSV/AkShare/Tushare/yfinance 行情源
data/universe_service.py 可保存和重放的股票池快照
engine/backtest.py       回测编排、执行与报告
engine/rebalance.py      无副作用的目标持仓差分与订单意图规划
tools/broker.py          现金、持仓、费用、滑点和成交约束
tests/                   单元、契约、等价与依赖边界测试
app.py

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
