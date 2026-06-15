# AGENTS.md — market-analyse-tool

## What this repo is

A stock analysis repository. An AI agent reads a prompt template from `prompts/`, queries **thsdk** (同花顺 Python SDK) for real-time Chinese A-share data, optionally references book excerpts from `doc/`, and outputs a formatted analysis.

## Entrypoints

- **No app code, no framework.** Everything runs through the AI agent (OpenCode/Sisyphus). The agent reads templates and generates analysis on demand.
- The only code dependency is `thsdk 1.7.18` (Python 3.13.5, pip 26.1.1). No `requirements.txt` or `pyproject.toml` exists — thsdk is installed globally.

## Trigger phrases

| User says | Template to load |
|---|---|
| `分析 X` / `分析 X` (default) | `prompts/短线分析.md` |
| 长线 / 基本面 / 估值 | `prompts/中长线分析.md` |
| 对比 / 比较 | `prompts/对比分析.md` |

Always match by **keyword**, not exact phrase.

## Prompts (`prompts/`)

Three analysis templates, each with template variables (`{stock_code}`, `{stock_name}`, `{market}`, `{date}`, `{stock_list}`). The agent must:

1. Read the correct template from file
2. Fill in template variables
3. Replace every `<blank>` in the output tables with actual thsdk results
4. Mark missing data as `"数据获取失败"` — never silently omit
5. If `doc/` has a book chapter relevant to the current price action or valuation logic, quote it as supporting evidence
6. End with a **one-sentence conclusion** + probability assessment

## thsdk usage

```python
from thsdk import THS
ths = THS()
ths.connect()   # required before any data query

# Key methods (see thsdk.THS for full API):
ths.market_data_cn("000001")        # real-time quote
ths.klines("000001", "D")           # daily K-lines
ths.depth("000001")                 # order book (level 2)
ths.big_order_flow("000001")        # large order flow
ths.call_auction_anomaly("000001")  # call auction anomaly detection
ths.news("000001")                  # recent news
ths.search_symbols("茅台")           # fuzzy symbol search
ths.complete_ths_code("000001")     # normalize stock code

ths.disconnect()  # cleanup
```

- `connect()` is **required** before any call — the SDK has no auto-connect.
- Stock codes are **string** types, typically 6 digits.
- `market_data_cn` returns a `Response` object — check `.error_msg` for failure.

## Books (`doc/`)

17 investment books in parallel formats (.md + .epub/.mobi/.azw3). All Chinese translations of classics:

- 聪明的投资者 (Graham), 日本蜡烛图技术 (Nison), 股市趋势技术分析 (Edwards), 海龟交易法则, 专业投机原理, 笑傲牛熊 (Weinstein), 投资中最简单的事, 手把手教你读财报2, 投资者的未来 (Siegel), 原则 (Dalio), 魔鬼经济学, 置身事内, etc.

When analyzing, search `doc/*.md` files for sections matching current stock behavior. Use grep/across the .md files — they contain full Chinese text.

## Git

- Single `main` branch, origin at `git@github.com:XiaoMing-branch/market-analyse-tool.git`
- Only 2 commits: initial + book/prompt setup
- Author: `Ming <149638375+XiaoMing-branch@users.noreply.github.com>`
- **No `.gitignore`** — be careful not to commit large files (epubs, mobis, azw3s are already tracked)
- **No tags, no stashes**

## Style conventions

- All content is **Simplified Chinese**
- Output formatting: tables for data points, **bold** for key numbers, `可能/概率` for uncertain claims
- cite `doc/` book references with inline attribution, e.g. `——本杰明·格雷厄姆《聪明的投资者》`
