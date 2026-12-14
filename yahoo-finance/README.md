# Yahoo Finance API

[English](#english) · [中文](#中文)

## English

This repo reads public Yahoo Finance data with Python or curl. You can look up a ticker's quote and fundamentals, price history, financial statements, news, and analyst ratings. You need one EveryInfra API key and no platform account or cookie. These 5 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 10 capabilities: <https://everyinfra.com/en/yahoo-finance-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/yahoo-finance
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py quote AAPL
python main.py history AAPL --out history.csv
python main.py financials AAPL --out financials.json
python main.py news AAPL --out news.csv
python main.py analyst AAPL
```

- Every command takes a ticker (for example AAPL), not a company name. Keep the market suffix if the ticker has one.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"yahoo_finance","action":"search","params":{"keyword":"AAPL"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `history`, `financials`, `news`, and `analyst` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `history` | $1.39 |
| `financials` | $1.39 |
| `news` | $1.39 |
| `analyst` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 5 Yahoo Finance capabilities are on the platform page: <https://everyinfra.com/en/yahoo-finance-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_pricing>

### All endpoints and prices

10 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Historical prices | `history` | $1.39 |
| Financial statements | `financials` | $1.39 |
| News | `news` | $1.39 |
| Analyst ratings | `analyst` | $1.39 |
| Options chains | `options` | $1.39 |
| Trending | `trending` | $1.39 |
| Earnings and EPS | `earnings` | $8.00 |
| Key statistics | `statistics` | $8.00 |
| Institutional holdings | `institutional_holdings` | $8.00 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/yahoo-finance-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_all>

### Fields

These are the fields that the 5 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `symbol` | Ticker symbol. |
| `sector` | Sector. |
| `industry` | Industry. |
| `market_cap` | Market capitalization. |
| `price` | Price as a number without a currency symbol; see currency. |
| `quote_type` | Instrument type (stock, ETF, index, cryptocurrency, and so on). |
| `pe_ratio` | Price-to-earnings ratio. |
| `dividend_yield` | Dividend yield. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/yahoo-finance-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_fields_search>

#### `history` (historical prices)

| Field | Meaning |
|---|---|
| `symbol` | Ticker symbol. |
| `date` | Date of this data row. |
| `open` | Opening price. |
| `high` | High price. |
| `low` | Low price. |
| `close` | Closing price. |
| `volume` | Trading volume. |
| `stock_splits` | Stock split records. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `dividends` | Dividend records. |

All parameters and fields: <https://everyinfra.com/en/yahoo-finance-api/history?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_fields_history>

#### `financials` (financial statements)

| Field | Meaning |
|---|---|
| `symbol` | Ticker symbol. |
| `income` | Income statement. |
| `balance_sheet` | Balance sheet. |
| `cash_flow` | Cash flow statement. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/yahoo-finance-api/financials?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_fields_financials>

#### `news` (news)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `symbol` | Ticker symbol. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/yahoo-finance-api/news?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_fields_news>

#### `analyst` (analyst ratings)

| Field | Meaning |
|---|---|
| `symbol` | Ticker symbol. |
| `recommendation_trend` | How the distribution of analyst ratings changes over time. |
| `upgrades_downgrades` | History of rating changes. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/yahoo-finance-api/analyst?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_fields_analyst>

### Tested

Before release, we ran the 5 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py quote AAPL` | 2026-11-29 18:48 | 1 | $0.001389 |
| `python main.py history AAPL --out history.csv` | 2026-11-29 18:48 | 22 | $0.001389 |
| `python main.py financials AAPL --out financials.json` | 2026-11-29 18:49 | 1 | $0.001389 |
| `python main.py news AAPL --out news.csv` | 2026-11-29 18:49 | 10 | $0.001389 |
| `python main.py analyst AAPL` | 2026-11-29 18:49 | 1 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Yahoo Finance 公开数据：按代码查股票报价和基本面、历史行情、财务报表、个股新闻和分析师评级。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 5 个接口每千次 $1.39，失败不收费。这个平台全部 10 个接口：<https://everyinfra.com/yahoo-finance-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/yahoo-finance
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py quote AAPL
python main.py history AAPL --out history.csv
python main.py financials AAPL --out financials.json
python main.py news AAPL --out news.csv
python main.py analyst AAPL
```

- 所有命令都传标的代码（如 AAPL），不收公司名；带市场后缀的代码要保留后缀。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"yahoo_finance","action":"search","params":{"keyword":"AAPL"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`history`、`financials`、`news`、`analyst` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 历史行情 | `history` | $1.39 |
| 财务指标 | `financials` | $1.39 |
| 财经新闻 | `news` | $1.39 |
| 分析师评级 | `analyst` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 10 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 历史行情 | `history` | $1.39 |
| 财务指标 | `financials` | $1.39 |
| 财经新闻 | `news` | $1.39 |
| 分析师评级 | `analyst` | $1.39 |
| 期权链 | `options` | $1.39 |
| 热榜 | `trending` | $1.39 |
| 财报与每股收益 | `earnings` | $8.00 |
| 统计指标 | `statistics` | $8.00 |
| 机构持仓 | `institutional_holdings` | $8.00 |

每个接口的参数和返回字段：<https://everyinfra.com/yahoo-finance-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_all>

### 返回字段

下面是这 5 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `name` | 名称。 |
| `symbol` | 股票代码。 |
| `sector` | 所属板块。 |
| `industry` | 所属行业。 |
| `market_cap` | 市值。 |
| `price` | 价格数值，不含货币符号；币种见 currency。 |
| `quote_type` | 标的类型（股票 / ETF / 指数 / 加密货币等）。 |
| `pe_ratio` | 市盈率。 |
| `dividend_yield` | 股息率。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/yahoo-finance-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_fields_search>

#### `history`（历史行情）

| 字段 | 含义 |
|---|---|
| `symbol` | 股票代码。 |
| `date` | 该条数据的日期。 |
| `open` | 开盘价。 |
| `high` | 最高价。 |
| `low` | 最低价。 |
| `close` | 收盘价。 |
| `volume` | 成交量。 |
| `stock_splits` | 拆股记录。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `dividends` | 分红记录。 |

完整参数和字段：<https://everyinfra.com/yahoo-finance-api/history?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_fields_history>

#### `financials`（财务指标）

| 字段 | 含义 |
|---|---|
| `symbol` | 股票代码。 |
| `income` | 利润表。 |
| `balance_sheet` | 资产负债表。 |
| `cash_flow` | 现金流量表。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/yahoo-finance-api/financials?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_fields_financials>

#### `news`（财经新闻）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `symbol` | 股票代码。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/yahoo-finance-api/news?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_fields_news>

#### `analyst`（分析师评级）

| 字段 | 含义 |
|---|---|
| `symbol` | 股票代码。 |
| `recommendation_trend` | 分析师评级分布随时间的变化。 |
| `upgrades_downgrades` | 评级调整历史。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/yahoo-finance-api/analyst?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_fields_analyst>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 5 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py quote AAPL` | 2026-11-29 18:48 | 1 | $0.001389 |
| `python main.py history AAPL --out history.csv` | 2026-11-29 18:48 | 22 | $0.001389 |
| `python main.py financials AAPL --out financials.json` | 2026-11-29 18:49 | 1 | $0.001389 |
| `python main.py news AAPL --out news.csv` | 2026-11-29 18:49 | 10 | $0.001389 |
| `python main.py analyst AAPL` | 2026-11-29 18:49 | 1 | $0.001389 |

`search` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "AAPL",
  "price": 358.54
}
```
