# AGENTS.md — market-analyse-tool

## What this repo is

A stock analysis repository. An AI agent reads a prompt template from `prompts/`, queries **thsdk** (同花顺 Python SDK) for real-time Chinese A-share data, optionally references book excerpts from `doc/`, and outputs a formatted analysis.

## Entrypoints

- **No app code, no framework.** Everything runs through the AI agent (OpenCode/Sisyphus). The agent reads templates and generates analysis on demand.
- The only code dependency is `thsdk 1.7.18` (Python 3.13.5, pip 26.1.1). `requirements.txt` locks the version (`thsdk~=1.7.18`) at the project root.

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

## thsdk 登录配置

thsdk 可通过游客账户连接（无需认证），但临时账户可能随时失效。**推荐**配置正式同花顺账户以保证连接稳定性。认证信息通过 `config.json` 文件配置，由 agent 在首次连接时读取。

### 认证流程

1. **读取配置**：从项目根目录 `config.json` 读取 `thsdk` 字段中的 `username`、`password` 和 `mac`（可选）
2. **初始化连接**：将配置传入 `THS` 构造函数：`THS({'username': '...', 'password': '...', 'mac': '...'})`
3. **连接验证**：调用 `connect()`，检查返回的 `Response.success` 属性。认证通过后调用 `search_symbols("茅台")` 测试数据连通性
4. **认证失败处理**：如 `connect()` 返回 `success=False` 或 `search_symbols()` 测试失败，全部 thsdk 数据请求跳过，统一标注 `数据获取失败（thsdk 认证未配置）`

### 代码示例

```python
from thsdk import THS
import json

# 1. 读取 config.json
with open("config.json") as f:
    config = json.load(f)

# 2. 构造 THS 实例（凭证传入构造函数，而非 connect()）
ths = THS(config.get("thsdk", {}))

# 3. 连接并检查结果
resp = ths.connect(max_retries=3)
if not resp.success:
    # 4. 认证失败 → 跳过所有 thsdk 查询
    print("数据获取失败（thsdk 认证未配置）")
    # 后续所有 thsdk 数据请求直接标注此信息
else:
    # 5. 验证数据连通性
    test = ths.search_symbols("茅台")
    if not test.success or not test.data:
        print("数据获取失败（thsdk 认证未配置）")
    else:
        # 认证通过，正常获取数据
        ...
```

### 凭证安全

- `config.json` 已在 `.gitignore` 中，**禁止手动移除或提交到 Git**
- 请勿在对话或日志中泄露用户名、密码或 MAC 地址
- 如需更换账户，直接修改 `config.json` 中的对应字段

### 无凭证情况

如未配置 `config.json`，thsdk 会自动使用**临时游客账户**。游客账户可正常使用但可能随时失效：

```
✅ TCP成功连接到服务器 account:thsguest_xxxxxxx mac:xx:xx:xx:xx:xx:xx
⚠️ 当前使用临时游客账户（仅供测试），建议使用您自己的账户以确保服务稳定性
```

当 agent 检测到游客账户时仍正常获取数据，但需注意：
- 游客账户可能随时过期，导致数据获取失败
- 如遇数据异常，优先检查是否为游客账户失效导致
- 建议配置正式账户以保证服务稳定性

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
1. **认证检查**：每个 thsdk 调用前先确认连接状态。若 `connect()` 返回 `success=False` 或后 续 `search_symbols()` 数据测试失败，判定 thsdk 不可用，所有数据直接标注 `数据获取失败（thsdk 认证未配置）`
2. **thsdk 优先**：每个数据点先用 thsdk 对应方法尝试
3. **thsdk 失败 → web_search / webfetch**：thsdk 返回 `success=False` 或字段为 `2147483648`（空值标记）时，立即用 web_search/webfetch 补充，**不能直接输出"数据获取失败"**
4. **web_search 也失败 → 标注来源**：标注 `数据获取失败（已尝试 thsdk + web_search）`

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

### 信号冲突裁决规则

当不同分析维度信号矛盾时（如技术面看空但估值面看多），按以下优先级裁决：

1. **价格行为**（K线形态、趋势阶段）— 最高权重
2. **成交量确认** — 验证价格行为有效性
3. **催化事件/时间线** — 若有即将兑现的催化剂，可覆盖价格行为
4. **估值** — 短线分析中权重最低（PE 可继续压缩）

**中长线分析优先级**：估值安全边际 > 基本面质量 > 周期位置 > 技术面

裁决原则：高优先级信号与低优先级信号矛盾时，以高优先级为准，但必须在报告中明确说明"尽管估值偏低，价格行为显示派发阶段，因此不建议此时入场"。**不能回避矛盾，必须正面裁决。**

### 输出质量验证（强制）

每次分析完成后、输出给用户前，必须执行以下检查：

- [ ] 所有模板中的空白字段已替换为实际数据（无遗漏）
- [ ] 同一数据在不同板块一致（如52周高低、市值、涨跌幅跨板块一致）
- [ ] 概率评估有方法论依据（引用基准概率+调整逻辑，不能凭感觉给出数字）
- [ ] R:R ≥ 1:1.5（否则明确标注"不推荐交易"）
- [ ] 入场规则包含确认条件（不仅是价格区间，必须有成交量/指标/确认信号）
- [ ] 矛盾信号已用信号优先级规则裁决并说明
- [ ] 仓位计算已给出具体数值（即使是示例计算）

### 边缘场景处理

| 场景 | 判断标准 | 处理方式 |
|------|----------|----------|
| IPO新股（<60交易日） | klines返回数据不足60根 | K线板块标注"数据不足"；估值用行业均值替代 |
| ST/特殊处理股 | 名称含"ST" | 涨跌停按5%计算；风险提示"特殊处理股票，风险极高" |
| 停牌股 | 成交量=0 | 标注"当前停牌"，仅分析停牌前数据和复牌预期 |
| 亏损公司 | 净利润<0 | PE标注"亏损，PE无意义"；改用PS或行业对标估值 |
| 周期股高位 | 行业为有色/化工/钢铁且PE极低 | PE在周期高点失真，需结合PB和产能周期判断 |
| 跨市场对比 | 混合A股/美股/港股 | 注意汇率换算、会计准则差异、流动性差异 |

## Books (`doc/`) — 书籍理论是分析框架，不是装饰

仓库包含 `doc/` 目录下所有 .md 格式的投资经典中文译本（数量随目录自动增减，与 .epub/.mobi/.azw3 双格式配套）：

> **书籍类别由自动分类规则动态识别**（扫描文件前50行按关键词判定），无需维护静态书名列表。分类涵盖技术分析、价值投资、财报分析、投资心理、宏观经济等大类，各类别适用分析类型见自动分类规则。

### 书籍自动分类规则

部分书籍无标准 `# 目录` 标题（如手把手教你读财报2、投资中最简单的事），或分类在表中已标注。如需自动推断书籍类别，按以下规则扫描文件前 50 行：

- **包含** "K线/趋势/形态/技术/蜡烛图/成交量" → **技术分析类**（适用于短线/对比）
- **包含** "估值/安全边际/护城河/复利/格雷厄姆/价值" → **价值投资类**（适用于中长线/对比）
- **包含** "财报/利润/现金流/资产负债表/营收/ROE" → **财报分析类**（适用于中长线）
- **包含** "宏观经济/政府/财政/央行/GDP/政策" → **宏观经济类**（适用于中长线）
- **包含** "原则/心理/行为/风险/决策" → **投资心理类**（适用于通用）
- **其他** → **通用类**

推断命令示例：
```bash
# 列出 doc/ 下所有 .md 文件
Get-ChildItem doc/*.md

# 读取书籍前 50 行并匹配关键词判断类别（PowerShell）
Select-String -Path doc\*.md -Pattern "K线|趋势|形态|技术|蜡烛图|成交量" -List
```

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
| 消息面 | 《笑傲牛熊》《原则》《魔鬼经济学》 | 按温斯坦阶段理论判断消息面驱动的阶段转换，72h窗口抓近期催化，同时回溯近6个月内关键转折点的消息面驱动因素（大涨/大跌/趋势反转），判断当前价格是否已充分反映已知消息 |

#### 中长线分析
| 分析维度 | 适用理论 | 理论指导的具体方法 |
|---------|---------|-----------------|
| 估值判断 | 《聪明的投资者》 | 按格雷厄姆安全边际公式计算内在价值区间，**不能凭感觉说"贵了"或"便宜了"** |
| 护城河 | 《投资中最简单的事》/《投资者的未来》 | 按书中护城河识别框架（品牌/网络效应/转换成本/规模优势）评估公司 |
| 财务质量 | 《手把手教你读财报2》/《一本书读懂财报》 | 按书中财报排雷法检查资产负债表、利润表、现金流 |
| 市场周期 | 《投资最重要的事》 | 按霍华德·马克斯的周期钟摆理论判断当前市场处于什么位置；⚠️ 如近6-12个月有显著价格转折（单日>8%或阶段>20%），需回溯该转折的宏观/行业消息面原因，验证周期判断 |
| 宏观背景 | 《置身事内》 | 分析中国宏观经济政策对行业的影响 |
| 风险管理 | 《原则》 | 按达利奥的原则评估风险敞口和应对策略 |

#### 对比分析
| 分析维度 | 适用理论 | 理论指导的具体方法 |
|---------|---------|-----------------|
| 横向比较 | 《投资者的未来》 | 按书中跨行业对比框架，比较营收增速/ROE/估值等核心指标 |
| 行业选择 | 《投资中最简单的事》 | 按书中"好行业、好公司、好价格"框架筛选 |
| 技术对比 | 《笑傲牛熊》 | 按温斯坦相对强弱线比较各股走势强弱，**不能只说"这个涨得多"** |
| 财报对比 | 《手把手教你读财报2》 | 逐项对比关键财务指标，排除财务风险 |

### 智能书籍筛选（**强制前置步骤**）

在开始 `### 执行流程` 之前，必须先执行智能筛选，从所有书籍中选出最相关的 Top 3-5 本，避免全量搜索的低效。

**总书数：动态（`doc/*.md` 下的所有书籍，当前 32 本），涵盖技术分析、价值投资、财报分析、投资心理、宏观经济等大类。**

#### 第一步：扫描所有书籍

执行以下命令列出所有书籍：

```bash
Get-ChildItem doc/*.md
```

对**每本书**读取前 20 行，提取书名和目录章节标题：

```python
Read(file, limit=20)  # 提取书名 + 目录章节标题
```

**TOC 识别规则**（按优先级）：
1. `# 目录` 或 `## 目录` — Markdown 标题式目录
2. `**目录**` — 加粗文字目录（如《投资中最简单的事》）
3. `目录` — 纯文字目录（如《原则》《股市趋势技术分析》）
4. `目 录` — 含空格的目录标记（如《手把手教你读财报2》）
5. `第X章` / `第X课` / `第X节` / `第X部分` — 章节序列特征
6. `## >>>>` / `******` — 非标准分隔符式章节标记（如《聪明的投资者》《原则》）
7. Markdown 链接 `[标题](xxx.xhtml)` — 链接式目录（如《股市趋势技术分析》）

**回退方案**：若前 20 行未匹配到以上任一 TOC 模式，则读取前 50 行（`Read(file, limit=50)`）以获取更多上下文。

> 已知约 2-3 本书无标准 `# 目录` 标题（如《股市趋势技术分析》使用链接式目录、《手把手教你读财报2》使用含空格的 `目 录`、《原则》使用 `******` 分隔符），需回退策略处理。

#### 第二步：关键词评分

根据分析类型提取特征关键词，逐本书评分（不区分大小写）：

> **说明**：以下关键词表是**固定评分标准**，确保筛选算法的确定性和可重复性。它与执行流程中的**动态搜索关键词**（从价格行为/估值特征中实时提取）用途不同：筛选阶段用固定词表保证一致性，搜索阶段用动态规则保证灵活性。

**短线/技术面分析关键词**：
```
趋势 | K线 | 支撑 | 阻力 | 成交量 | 均线 | 突破 | 回调 | 反转 | 买卖点 | 止损 | 形态 | 蜡烛图 | 阶段
```

**中长线/估值面分析关键词**：
```
估值 | 安全边际 | 护城河 | 复利 | ROE | 股息 | 长期持有 | 市场周期 | 财报 | 财务 | 行业分析 | 宏观
```

**对比分析关键词**：
```
对比 | 比较 | 相对 | 行业 | 板块 | 选择 | 排名 | 指标
```

**评分规则**：
- **基础分** = 书本目录中匹配到的关键词数量。TOC 中的章节标题每命中 1 个关键词计 1 分
- **书名加分**：书名含"蜡烛图"/"技术"/"短线"/"交易"/"操盘"等技术类词汇 → **+2**（短线分析时）
  书名含"价值"/"投资"/"估值"/"财报"/"经济"/"原则"等价值类词汇 → **+2**（中长线分析时）
- **总分** = 基础分 + 书名加分

#### 第三步：选取 Top 3-5

1. **排序**：按总分降序排列所有书籍
2. **截取**：取前 3-5 本（最少 3 本，最多 5 本）
3. **执行**：仅对这 3-5 本书执行 `### 执行流程` 中的深度搜索（grep → 定位章节 → 引用原文）

**边界处理**：
| 情况 | 处理方式 |
|------|---------|
| 匹配书籍 < 3 本 | 取所有匹配书籍 + 补充经典通用投资原理书籍（如《原则》《魔鬼经济学》《股票投资入门进阶与实战》等通用类）至 3 本 |
| 匹配书籍 > 5 本 | 只取 Top 5 |
| 多本书同分 | 优先分析类型匹配度高的书名（如短线分析中，技术分析类 > 价值投资类），仍同分则随机选取 |

#### 完整示例：贵州茅台（600519）短线分析

**上下文**：用户请求"分析 600519"，触发短线模板。股票当前处于横盘整理阶段，成交缩量，关键价位 200 元附近。

**第一步 — 扫描**：
```bash
Get-ChildItem doc/*.md
Read("doc/日本蜡烛图技术*.md", limit=20)    # # 目录 → 第二章 历史背景, 第三章 蜡烛图的绘制方法, 第四章 反转形态...
Read("doc/股市趋势技术分析*.md", limit=20)  # 目录 → [第一部分 技术理论], [第1章 交易与投资的技术方法]...
Read("doc/笑傲牛熊*.md", limit=20)          # # 目录 → 第1章 一切从这里开始, 第2章 读千份盈利预测不如看一眼股票图形...
# ...（每本书执行 1 次 Read）
```

**第二步 — 评分**（短线关键词匹配结果）：

| 书籍 | 分类 | TOC 中匹配的关键词 | 基础分 | 书名加分 | 总分 |
|------|------|-------------------|:------:|:--------:|:----:|
| 《股市趋势技术分析》 | 技术分析 | 趋势、反转、形态、支撑、成交量、突破、回调 | 7 | +2 | **9** |
| 《日本蜡烛图技术》 | 技术分析 | 反转、K线、形态、蜡烛图、趋势 | 5 | +2 | **7** |
| 《笑傲牛熊》 | 技术分析 | 阶段、趋势、突破 | 3 | +2 | **5** |
| 《专业投机原理》 | 技术分析 | 趋势、支撑、止损 | 3 | +2 | **5** |
| 《海龟交易法则》 | 技术分析 | 突破、止损、趋势 | 3 | +2 | **5** |
| 《股票大作手操盘术》 | 技术分析 | 买卖点、趋势、突破 | 3 | +2 | **5** |
| 《聪明的投资者》 | 价值投资 | 估值、安全边际、投资者 | 3 | 0 | **3** |
| 《投资中最简单的事》 | 价值投资 | 估值、投资 | 2 | 0 | **2** |
| （其余 9 本） | — | 0-1 个通用匹配 | 0-1 | 0 | **0-1** |

**第三步 — 选取**：Top 5 本 = 《股市趋势技术分析》(9) > 《日本蜡烛图技术》(7) > 《笑傲牛熊》(5) = 《专业投机原理》(5) = 《海龟交易法则》(5) = 《股票大作手操盘术》(5)

评分相同时优先选技术分析类 → 最终选取前 5 本：**《股市趋势技术分析》《日本蜡烛图技术》《笑傲牛熊》《专业投机原理》《海龟交易法则》**

仅对这 5 本执行 `### 执行流程` 的深度搜索，其余 12 本不再搜索。

### 执行流程（**强制**）

**每次分析必须执行以下步骤，不可跳过：**

1. **搜索书籍**：对 `### 智能书籍筛选` 选出的 Top 3-5 本书执行 grep 搜索（不再搜索全部书籍），关键词按以下规则动态生成：

   **关键词生成规则（根据分析上下文动态构建，而非固定列表）：**

   - **短线/技术面**：从当前股票的**价格行为**中提取关键词（如趋势方向→"趋势/突破/回调"，K线特征→"锤子线/吞没/十字星"，成交量变化→"放量/缩量/成交量"，支撑阻力位→"支撑/阻力"，买卖信号→"买卖点/止损/反转"）
   - **中长线/估值面**：从当前股票的**估值与财务特征**中提取关键词（如估值水平→"估值/PE/PB/安全边际"，竞争优势→"护城河/复利/ROE"，持有策略→"股息/长期持有"，市场阶段→"市场周期/均值回归"）
   - **资金面**：从**资金行为**中提取关键词（如主力动向→"主力/资金流向/净流入/持仓"，仓位管理→"仓位管理/加减仓"）
   - **消息面**：从**市场情绪与事件**中提取关键词（如情绪→"市场情绪/恐慌/贪婪"，事件→"新闻/预期差/政策/公告/合同/收购/财报"）
     - ⚠️ **历史回溯规则**：如果该股近6个月有显著转折（单日>8%或阶段>20%），必须强制回溯该时点的消息面事件。搜索关键词需额外包含：该转折点前后的日期范围 + 事件关键词
       - 示例（美股）：`"IBM+OpenAI+June+2026"`、`"Accenture+guidance+cut+June+2026"`
       - 示例（A股）：`"贵州茅台+提价+2026年1月"`、`"宁德时代+欧洲建厂+2026年3月"`
   - **通用**：从当前股票的**走势行为特征**中提取关键词（例如"横盘"、"放量"、"突破"、"新高"、"IPO"、"超跌"、"反弹"）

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

### 常用搜索命令（动态构建）

不要使用固定的 grep 命令。根据当前分析类型和股票特征，**动态构建搜索命令**：

**步骤 1：列出搜索目标**
```bash
# 先用下面任一命令列出所有 .md 书籍文件：
Get-ChildItem doc/*.md                                                   # PowerShell
# 或使用 OpenCode glob 工具：glob("doc/*.md")
```

**步骤 2：确定搜索关键词**
- 从当前分析上下文中提取 2-4 个最具区分度的关键词（参考上方"关键词生成规则"）
- 优先使用与当前股票走势/估值/资金行为直接相关的词汇

**步骤 3：构建 grep 命令**
```bash
# 模板：grep -i "关键词1\|关键词2\|关键词3" doc/文件名.md
# 示例（动态生成，非固定）：
grep -i "趋势\|突破\|成交量" doc/日本蜡烛图技术*.md                       # 短线 — 从价格行为提取
grep -i "估值\|安全边际\|ROE" doc/聪明的投资者*.md                        # 中长线 — 从估值特征提取
grep -i "主力\|资金流向\|放量" doc/股市趋势技术分析*.md                   # 资金面 — 从资金行为提取

# 跨文件搜索全部书籍：
foreach ($f in Get-ChildItem doc/*.md) { Select-String -Path $f -Pattern "趋势|支撑|突破" | Select-String -NotMatch "目录" }
```

**优先级**：先搜索分类匹配的书籍（技术分析类 → 短线，价值投资/财报类 → 中长线），再扩展到其他类别。

## Git

- Single `main` branch, origin at `git@github.com:XiaoMing-branch/market-analyse-tool.git`
- 14 commits: initial setup → book/prompts → thsdk auth/config → dynamic doc/filtering → prompt fallbacks → message面 rules
- Author: `Ming <149638375+XiaoMing-branch@users.noreply.github.com>`
- **`.gitignore` exists** — excludes epub/mobi/azw3, __pycache__/, .env, config.json, output/
- **`requirements.txt` exists** — locks thsdk~=1.7.18
- **No tags, no stashes**

## Style conventions

- All content is **Simplified Chinese**
- Output formatting: tables for data points, **bold** for key numbers, `可能/概率` for uncertain claims
- cite `doc/` book references with inline attribution, e.g. `——本杰明·格雷厄姆《聪明的投资者》`
