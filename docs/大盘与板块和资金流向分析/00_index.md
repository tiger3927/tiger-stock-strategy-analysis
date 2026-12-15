# 大盘与板块和资金流向分析 模块

## 模块定位

本模块是 `tiger-stock-strategy-analysis` 技能的子模块，负责对**不同交易市场**进行大盘走势、板块轮动和资金流向的综合分析。

根据当前连接的市场类型，加载对应的分析文档作为 AI 执行指令。所有市场的分析报告名称统一由下方的「市场子模块」表格定义，**不得自定义名称或路径**。

---

## 执行流程（AI 必须严格按此顺序执行）

### 第 1 步：获取市场数据

使用 `get_market_data.py` 获取结构化价格数据：

```bash
# 美股示例
python scripts/get_market_data.py --market us_stocks --batch us-all --output json

# 加密货币示例
python scripts/get_market_data.py --market crypto --batch crypto-all --output json
```

> 可用 `--list-batches` 查看当前市场所有预设批次。
>
> **ICI 资金流数据**（美股专用）：
> ```bash
> # 股基+ETF 综合净流入 + 货币基金 AUM（一次获取）
> python scripts/get_market_data.py --fetch-url all --output json
> ```
>
> **全局经济日历**（所有市场共享，每小时 1 次）：
> ```bash
> # 非农/CPI/FOMC/央行利率等全部经济事件
> python scripts/get_market_data.py --fetch-url calendar --output json
> ```
>
> **🔴 日线 K 线序列（`--bars`，2026-11-29 新增）**——算多窗口变化率(d1/d3/d5/d10/d20)、
> 20 日高低与回撤(off_hi20)、量能比 vol5/vol20 时**必须用它**：
> ```bash
> # 单标的列表 / 与预设批次组合 / 历史回放
> python scripts/get_market_data.py --bars SPY,QQQ,^TNX --period 4mo --out tests/bars.json
> python scripts/get_market_data.py --market us_stocks --batch us-all --bars BRK.B --period 4mo --out tests/bars.json
> python scripts/get_market_data.py --bars SPY,BRK.B --period 3mo --end 2025-06-30 --out tests/bars.json
> ```
> 每个 ticker 返回 `bars[]`（逐日 OHLCV）+ 已算好的 `px/date/d1/d3/d5/d10/d20/hi20/lo20/`
> `off_hi20/hi_period/lo_period/vol5v20/vol_last`，直接引用即可，不必自己遍历算。
>
> **禁止绕过脚本取 Yahoo 行情**（临时脚本同样适用）：不得写 `yf.download(...)`、
> `yf.Ticker(t).history(...)`、`yf.Ticker(t).info`、`yf.Ticker(t).options` 或裸
> `requests`/`curl_cffi` 直连 Yahoo。绕过 = 同时丢掉代理闸 + 缓存 + 速率闸：本机出口 IP
> 已被 Yahoo 风控（原生路径实测 9/9 全 `YFRateLimitError`、裸连 403），走脚本的 socks5h 代理
> 通道才通。2026-11-29 一次大盘分析里，临时脚本 `yf.download(37 只, threads=True)` 37 只全灭，
> 改写走脚本通道后全部取到。确需 DataFrame 时用
> `from get_market_data import get_history_dataframe`（内部已含代理 + 缓存 + 速率闸）。
>
> **无成交量序列**（`^TNX`、`DX-Y.NYB`、`^VIX` 等指数族）：`vol5v20=null`、`bars[].volume=null`，
> 并带 `volume_note` 提示。**不得自行 `sum(volumes)/len(volumes)`**——该字段在 Yahoo 整列为 0，
> 自己除会 `float division by zero`（2026-11-29 大盘报告 `采集脚本失败项` 实录）。

### 第 2 步：执行分析

加载对应市场的分析文档（见下方「市场子模块」表格），按文档中的执行流程逐步分析。

> **⚠️ 输出格式铁律**：分析过程在内部完成，**不得向用户输出分析过程的中间文本**。最终只输出【六、输出模板】规定的 JSON 结果。如果分析文档的 Step 中有「结论输出」要求，那是要求填入 JSON 字段，不是输出给用户看。

### 第 3 步：以 JSON 格式输出（不保存 JSON 文件）

分析完成后，**以 JSON 格式输出结果（不保存 JSON 文件）**。智能体只需在回答中携带完整 JSON 内容，量化系统收到后会自动记录为分析报告（报告名称见「市场子模块」表格），后续其他模块可通过 `cta_report_get` 直接读取该报告。

> **⚠️ 输出铁律**：
> - JSON 格式**必须严格遵循**子文档【六、输出模板】中定义的完整结构
> - **所有字段必须保留**，即使数据不可得也要填入 `missing` 或 `null`，不得删除字段
> - 字段名**必须与模板完全一致**（中文 key），不得自行改用英文或其他命名
> - 输出前逐项核对子文档的输出前自检清单，确认无遗漏

---

## 数据获取工具

| 工具 | 用途 | 文档 |
|------|------|------|
| `get_market_data.py` | 获取结构化价格数据（含均线、52周百分位） | 见上方示例 |
| `get_market_data.py --bars` | **逐日 K 线序列 + 多窗口变化率 + 量能比**（做趋势/量能/回撤分析的唯一合法取 bar 入口） | 见上方「日线 K 线序列」 |
| `cta_report_get`（vnpy_mcp） | 读取分析报告（量化系统自动保存） | [vnpy_mcp.md](../vnpy_mcp.md) |

---

## 市场子模块

> **⚠️ 报告名称铁律**：以下表格中的「报告名称」是所有 AI 智能体读取分析报告的**唯一依据**（通过 `cta_report_get` 获取）。新增市场时必须在此表注册报告名称，**不得自定义名称或路径**。

| 市场名 | 分析文档 | 数据批次 | 报告名称（cta_report_get report_kind） | 说明 |
|---------|---------|---------|---------|------|
| 美股 | [美股](美股市场.md) | us-all（含指数、宏观、板块、风格、龙头个股） | `美股大盘与板块和资金流向分析` | 适用于 IB gateway 连接的美股交易 |
| 加密货币 | [加密货币](加密货币市场.md) | crypto-all（含核心、L1、DeFi、Meme、基础设施） | `加密货币大盘与板块和资金流向分析` | 适用于 Binance 等数字币交易 |
| 中国期货 | 待补充 | 待补充 | `中国期货大盘与板块和资金流向分析` | 适用于 CTP 等期货网关 |
| 中国A股 | 待补充 | 待补充 | `中国A股大盘与板块和资金流向分析` | 适用于 XTP 等股票网关 |
| 港股 | 待补充 | 待补充 | `港股大盘与板块和资金流向分析` | 适用于 IB gateway 连接的港股交易 |
| 台股 | 待补充 | 待补充 | `台股大盘与板块和资金流向分析` | 适用于 IB gateway 连接的台股交易 |
| 日股 | 待补充 | 待补充 | `日股大盘与板块和资金流向分析` | 适用于 IB gateway 连接的日股交易 |
