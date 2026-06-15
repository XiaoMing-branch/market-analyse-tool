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
5. Search `doc/` books first to determine the analytical framework for each section, then use that framework to interpret data — **never reverse-engineer a conclusion and find matching quotes**
6. Each analytical conclusion **must** reference the specific book theory and method used (not gut feeling)
7. End with a **one-sentence conclusion** + probability assessment

## thsdk API 参考

thsdk 1.7.18 提供四大类接口。所有接口返回 `Response` 对象，通过 `.error_msg` 检查失败，`.df` 转为 DataFrame。

### 基础用法

```python
from thsdk import THS

with THS() as ths:          # 自带 connect/disconnect，推荐
    # 或手动：
    # ths = THS(); ths.connect()

    # 1. 解析股票代码（名称/短码 → 完整 THSCODE）
    resp = ths.search_symbols("茅台")
    thscode = resp.data[0]["THSCODE"]   # → "USHA600519"

    # 2. 查询数据
    resp = ths.market_data_cn(thscode, "基础数据")
    df = resp.df                         # → DataFrame
```

### ① 国内行情接口（固定长度代码）

| 方法 | 说明 | 适用模板 |
|------|------|----------|
| `klines(ths_code, interval="day", count=100, adjust="")` | K线数据。interval: `1m/5m/15m/30m/60m/120m/day/week/month` | 短线/中长线/对比 |
| `intraday_data(ths_code)` | 日内分时数据（价格、成交量、领先指标） | 短线 |
| `min_snapshot(ths_code, date=None)` | 历史分时快照 | 短线 |
| `tick_level1(ths_code)` | 3秒 tick 成交数据 | 短线 |
| `tick_super_level1(ths_code, date=None)` | 超级盘口（含委托档位明细） | 短线 |
| `depth(ths_code)` | 5档盘口深度 | 短线 |
| `order_book_ask(ths_code)` | 卖方深度（卖一到卖五） | 短线 |
| `order_book_bid(ths_code)` | 买方深度（买一到买五） | 短线 |
| `big_order_flow(ths_code)` | 大单流向（主力净流入/流出） | 短线/对比 |
| `call_auction(ths_code)` | 集合竞价数据 | 短线 |
| `call_auction_anomaly(ths_code)` | 竞价异动检测 | 短线 |
| `corporate_action(ths_code)` | 公司行为（分红、送股、拆合） | 中长线 |

### ② 板块与列表接口

| 方法 | 说明 | 适用模板 |
|------|------|----------|
| `ths_industry()` | 同花顺行业板块列表（~90个） | 短线/中长线/对比 |
| `ths_concept()` | 同花顺概念板块列表（~390个） | 短线/中长线/对比 |
| `block(block_id)` | 指定板块数据 | 短线/中长线/对比 |
| `block_constituents(link_code)` | 板块成分股列表 | 短线/对比 |
| `market_data_block(block_code, query_key="基础数据")` | 板块行情数据 | 短线/中长线/对比 |
| `index_list()` | 指数列表（上证/深证/创业板等） | 短线 |
| `stock_cn_lists()` | A股全部股票列表 | 对比 |
| `stock_hk_lists()` | 港股列表 | — |
| `stock_us_lists()` | 美股列表 | — |
| `fund_etf_lists()` | ETF基金列表 | — |
| `futures_lists()` | 期货列表 | — |
| `bond_lists()` | 债券列表 | — |
| `forex_list()` | 外汇列表 | — |

### ③ 通用市场查询（多市场 + 自定义 query_key）

`query_key` 控制返回字段集，常见取值：

| query_key | 返回字段 |
|-----------|----------|
| `"基础数据"` | 价格/涨跌幅/成交量/成交额/开盘/最高/最低/昨收/换手率 |
| `"汇总"` | 基础数据 + 市值/市盈率/市净率 |
| `"估值"` | PE/PS/PB/PCF 及其分位值 |
| `"财务"` | 营收/净利润/毛利率/ROE |
| `"资金流向"` | 主力净流入/超大单/大单/中单/小单 |

| 方法 | 说明 |
|------|------|
| `market_data_cn(ths_code, query_key="基础数据")` | A股市场数据 |
| `market_data_us(ths_code, query_key="基础数据")` | 美股市场数据 |
| `market_data_hk(ths_code, query_key="基础数据")` | 港股市场数据 |
| `market_data_index(ths_code, query_key="基础数据")` | 指数行情数据（大盘/板块指数） |
| `market_data_block(block_code, query_key="基础数据")` | 板块行情数据 |

支持传入列表批量查询，如 `ths.market_data_cn(["USHA600519", "USZA300033"], "汇总")` 一次获取多只股票的估值数据。

### ④ 杂项工具

| 方法 | 说明 | 适用模板 |
|------|------|----------|
| `search_symbols(pattern, needmarket="")` | 模糊查询证券（名称/代码/拼音） | 所有 |
| `query_securities(pattern, needmarket="")` | 更全面的证券查询（含行业/概念标签） | 所有 |
| `complete_ths_code(ths_code)` | 补齐完整 THSCODE | 所有 |
| `wencai_query(query)` | 问财查询（如"贵州茅台2024年营收"） | 中长线 |
| `wencai_nlp(nlp_query)` | 问财自然语言查询 | 中长线 |
| `news(ths_code, count=10)` | 近期新闻公告 | 短线 |
| `ipo_calendar()` | IPO日历 | — |
| `ipo_info(code)` | IPO详细信息 | — |

### 查询策略

1. **先用短码/名称搜索**：`search_symbols("茅台")` 或 `query_securities("300033")` 得到完整 THSCODE
2. **THSCODE 格式**：`USHA`=沪A, `USZA`=深A, `USTM`=北交所, `USHI`=上证指数, `USZI`=深证指数, `UNQQ`=美股, `UFXB`=外汇
3. **估值数据**：`market_data_cn(thscode, "估值")` 获取 PE/PB/PS 及历史分位
4. **板块分析**：先用 `ths_industry()` 列出行业，再用 `market_data_block(link_code)` 查板块行情
5. **财务数据**：优先 `market_data_cn(thscode, "财务")`，回退用 `wencai_query()` 或 web_search 补充
6. **资金流向**：`market_data_cn(thscode, "资金流向")` 获取各类资金细分
7. **盘口深度**：`depth()` + `order_book_ask/bid()` 组合使用

### 数据源降级策略（重要）

thsdk 的不同接口支持不同市场。执行分析时，**必须**按以下优先级链尝试获取数据。

**优先级规则**：
1. **thsdk 优先**：每个数据点先用 thsdk 对应方法尝试
2. **thsdk 失败 → web_search / webfetch**：thsdk 返回 `success=False` 或字段为 `2147483648`（空值标记）时，立即用 web_search/webfetch 补充，**不能直接输出"数据获取失败"**
3. **web_search 也失败 → 标注来源**：标注 `数据获取失败（已尝试 thsdk + web_search）`

**市场差异（重要）**：

| 数据类型 | A股 (USHA/USZA) | 美股 (UNQQ) | 港股 (UFXH) |
|---------|----------------|-------------|-------------|
| 实时行情 | `market_data_cn` ✅ 全 query_key | `market_data_us` ✅ 仅"基础数据"/"每股净资产"/"财务指标" | `market_data_hk` |
| K线/分时 | `klines`/`intraday_data` ✅ | ❌ 不支持 → **web_search** | ❌ 不支持 |
| 盘口深度 | `depth`/`order_book_*` ✅ | ❌ 不支持 → **web_search** | ❌ 不支持 |
| 大单流向 | `big_order_flow` ✅ | ❌ 不支持 → **web_search** | ❌ 不支持 |
| 竞价异动 | `call_auction_anomaly` ✅ | ❌ 不支持 | ❌ 不支持 |
| 板块/行业 | `ths_industry`/`block` ✅ | ❌ 不支持 → **web_search** | ❌ 不支持 |
| 财务/估值 | `market_data_cn("财务"/"估值")` ✅ | 仅"每股净资产"/"财务指标" → 缺的用 **web_search** | 有限 |
| 新闻 | `news` ✅ (v1.7.18+) | ❌ 不支持 → **web_search** | ❌ 不支持 |

**web_search 推荐站点**（按优先级）：
- 美股：Yahoo Finance (finance.yahoo.com)、Google Finance、CNBC、StockAnalysis.com
- A股：东方财富、同花顺、雪球
- 通用：Investing.com、MarketScreener

**编码问题处理**：thsdk 返回的 DataFrame 列名可能是乱码，用 `resp.df` 时按 `iloc[:, col_index]` 取值，或直接用 `resp.data`（dict/list）避免编码问题。

## Books (`doc/`) — 书籍理论是分析框架，不是装饰

仓库有 17 本投资经典的中文译本（.md + .epub/.mobi/.azw3 双格式）：

| 分类 | 书名 | 适用分析类型 |
|------|------|-------------|
| 技术分析 | 日本蜡烛图技术、股市趋势技术分析、专业投机原理、海龟交易法则、笑傲牛熊、股票大作手操盘术 | **短线** / **对比** |
| 价值投资 | 聪明的投资者、投资中最简单的事、投资最重要的事、投资者的未来 | **中长线** / **对比** |
| 财报分析 | 手把手教你读财报2、一本书读懂财报 | **中长线** |
| 投资心理 | 原则、魔鬼经济学、股票投资入门进阶与实战 | **通用** |
| 宏观经济 | 置身事内 | **中长线** |

### 核心原则

**书籍理论 > 数据 > 结论。** 顺序不可颠倒：
1. 先搜索 doc/ 找到本次分析适用的**理论框架**
2. 再用 thsdk/web_search **获取数据**
3. 然后用该理论审视数据，**得出有理论依据的判断**
4. 最后在报告中**引用原文**说明"为什么这么判断"

> ❌ 错误：先凭感觉下结论，再找本书贴一句看上去像的话
> ✅ 正确：按书中的方法分析数据，结论自然成立，原文引用佐证

### 每类分析的理论框架标准

#### 短线分析
| 分析维度 | 适用理论 | 理论指导的具体方法 |
|---------|---------|-----------------|
| K线形态 | 《日本蜡烛图技术》 | 按书中形态识别标准判断多空信号（如锤子线、吞没、十字星），**不能凭感觉说"看起来涨"** |
| 趋势方向 | 《股市趋势技术分析》/《笑傲牛熊》 | 按温斯坦阶段理论（阶段1-4）判断当前处于哪个阶段；按道氏理论确认趋势层级 |
| 支撑阻力 | 《专业投机原理》 | 按书中1-2-3法则、2B法则判断趋势反转和关键价位；**不能随便画两条线说"这是支撑"** |
| 成交量 | 《股市趋势技术分析》/《海龟交易法则》 | 按量价关系原则判断突破有效性、背离信号 |
| 资金管理 | 《专业投机原理》/《海龟交易法则》 | 按书中仓位管理原则设定止损、止盈、仓位比例 |
| 买卖时机 | 《股票大作手操盘术》 | 按利弗莫尔的关键点交易法判断进场/离场信号 |

#### 中长线分析
| 分析维度 | 适用理论 | 理论指导的具体方法 |
|---------|---------|-----------------|
| 估值判断 | 《聪明的投资者》 | 按格雷厄姆安全边际公式计算内在价值区间，**不能凭感觉说"贵了"或"便宜了"** |
| 护城河 | 《投资中最简单的事》/《投资者的未来》 | 按书中护城河识别框架（品牌/网络效应/转换成本/规模优势）评估公司 |
| 财务质量 | 《手把手教你读财报2》/《一本书读懂财报》 | 按书中财报排雷法检查资产负债表、利润表、现金流 |
| 市场周期 | 《投资最重要的事》 | 按霍华德·马克斯的周期钟摆理论判断当前市场处于什么位置 |
| 宏观背景 | 《置身事内》 | 分析中国宏观经济政策对行业的影响 |
| 风险管理 | 《原则》 | 按达利奥的原则评估风险敞口和应对策略 |

#### 对比分析
| 分析维度 | 适用理论 | 理论指导的具体方法 |
|---------|---------|-----------------|
| 横向比较 | 《投资者的未来》 | 按书中跨行业对比框架，比较营收增速/ROE/估值等核心指标 |
| 行业选择 | 《投资中最简单的事》 | 按书中"好行业、好公司、好价格"框架筛选 |
| 技术对比 | 《笑傲牛熊》 | 按温斯坦相对强弱线比较各股走势强弱，**不能只说"这个涨得多"** |
| 财报对比 | 《手把手教你读财报2》 | 逐项对比关键财务指标，排除财务风险 |

### 执行流程（**强制**）

**每次分析必须执行以下步骤，不可跳过：**

1. **搜索书籍**：用 `bash grep` 搜索 `doc/*.md`，关键词组合取决于分析类型：
   - **短线/技术面**：趋势/支撑/阻力/成交量/均线/突破/回调/反转/买卖点/止损
   - **中长线/估值面**：估值/安全边际/护城河/复利/roe/股息/长期持有/市场周期
   - **资金面**：主力/资金流向/持仓/仓位管理
   - **消息面**：市场情绪/新闻反应/预期差
   - 通用：用当前股票走势特征关键词（如"横盘"、"放量"、"突破"、"新高"、"IPO"）

2. **定位章节**：找到与当前股票走势/估值/行为最匹配的段落（至少定位 1-2 个相关段落）

3. **引用原文**：每个分析维度的结论都必须引用书籍理论作为判断依据，格式：
   > *"原文内容"* ——《书名》

4. **如未找到直接匹配**：退而求其次引用经典原理（如格雷厄姆安全边际、温斯坦阶段理论、蜡烛图形态等），并说明"当前走势与XX理论相似"

### 报告中的表达方式

每个分析结论不能只说"是什么"，必须说"依据XX理论，判断为XX"。示例：

```
❌ 股价在200元附近有支撑（只说了位置，没说为什么）
✅ 依据《专业投机原理》1-2-3法则，股价在$200处形成突破前低后的第一次回踩，该位置为关键支撑
```

```
❌ 估值偏高（只有结论，没有依据）
✅ 按《聪明的投资者》安全边际原则，当前PE 31x高于近5年中枢25x，安全边际不足15%，估值偏高
```

### 常用搜索命令

```bash
grep -i "趋势\|支撑\|突破" doc/*.md      # 短线技术形态
grep -i "估值\|安全边际\|护城河" doc/*.md  # 中长线估值
grep -i "成交量\|放量\|缩量" doc/*.md      # 资金/量价
grep -i "止损\|仓位\|风险" doc/*.md        # 风险管理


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
