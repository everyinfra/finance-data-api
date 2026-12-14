# Polymarket API

[English](#english) · [中文](#中文)

## English

This repo reads public Polymarket data with Python or curl. You can list prediction markets and events and read a market's recent trades. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $6.81 per 1,000 calls, and failed calls are not charged. All 3 capabilities: <https://everyinfra.com/en/polymarket-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/polymarket
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py markets --out markets.csv
python main.py events --out events.csv
python main.py trades "<market slug>" --out trades.csv
```

- For `trades`, pass a market's slug, condition_id or link; use the `slug` from a `markets` row. Trades come newest first, up to 100 per call.
- `markets` sorts by total volume by default; `--status open` keeps only markets still trading.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- `--pages N` follows `next_page_token` for N pages. Each page is billed on its own.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"polymarket","action":"markets","params":{}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `events` and `trades` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `markets` | $6.81 |
| `events` | $6.81 |
| `trades` | $6.81 |

- Billing is per call, about $0.0068 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `markets` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.
- Each page fetched with `--pages` is billed on its own.

### All endpoints and prices

3 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Markets | `markets` | $6.81 |
| Events | `events` | $6.81 |
| Trades | `trades` | $6.81 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/polymarket-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `markets` (markets)

| Field | Meaning |
|---|---|
| `id` | Polymarket ID of the market or event, as a string. |
| `condition_id` | The market's on-chain condition ID (0x...); pass it as `market` to trades. |
| `slug` | Short name of the market or event in Polymarket links; a market slug works as `market` for trades. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `description` | Summary or description, usually shorter than text. |
| `status` | open (still trading) or closed (finished). |
| `winning_outcome` | The winning side of a resolved market, such as Yes; absent before resolution. |
| `outcomes` | The outcomes you can buy, each with label, token_id and price (0 to 1, readable as the market-implied probability; 1 for the winner after resolution). |
| `volume_usd` | Total traded value in US dollars. |
| `volume_7d_usd` | Traded value in the last 7 days, US dollars (markets). |
| `tags` | Tags; absent when there are none. |
| `event_id` | ID of the parent event (markets). |
| `event_slug` | Short name of the parent event (markets). |
| `event_title` | Title of the parent event (markets). |
| `image_url` | Image link. |
| `start_at` | Start time, ISO 8601 UTC. |
| `end_at` | Scheduled end time, ISO 8601 UTC. |
| `closed_at` | Actual close time, ISO 8601 UTC; absent while open. |
| `created_at` | Creation time, same format as posted_at. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/polymarket-api/markets?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_en_fields_markets>

#### `events` (events)

| Field | Meaning |
|---|---|
| `id` | Polymarket ID of the market or event, as a string. |
| `slug` | Short name of the market or event in Polymarket links; a market slug works as `market` for trades. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `description` | Summary or description, usually shorter than text. |
| `tags` | Tags; absent when there are none. |
| `status` | open (still trading) or closed (finished). |
| `market_count` | Number of markets in the event (events). |
| `resolution_source` | The resolution source the event names (events). |
| `image_url` | Image link. |
| `start_at` | Start time, ISO 8601 UTC. |
| `end_at` | Scheduled end time, ISO 8601 UTC. |
| `created_at` | Creation time, same format as posted_at. |
| `markets` | Markets of the event (events, up to 10), each with id, condition_id, slug, title, status, outcomes and volume_usd. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `liquidity_usd` | Current order-book liquidity in US dollars. |

All parameters and fields: <https://everyinfra.com/en/polymarket-api/events?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_en_fields_events>

#### `trades` (trades)

| Field | Meaning |
|---|---|
| `tx_hash` | On-chain transaction hash of the trade (trades). |
| `order_hash` | Hash of the order behind the trade (trades). |
| `side` | BUY or SELL, from the maker's side (trades). |
| `outcome` | The outcome traded, such as Yes or a team name (trades). |
| `price` | Trade price, 0 to 1 (trades). |
| `shares` | Shares traded (trades). |
| `amount_usd` | Trade value in US dollars (trades). |
| `fee_usd` | Fee in US dollars (trades). |
| `traded_at` | Trade time, ISO 8601 UTC (trades). |
| `market_slug` | Slug of the traded market (trades). |
| `condition_id` | The market's on-chain condition ID (0x...); pass it as `market` to trades. |
| `token_id` | ID of the outcome token traded (trades). |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `maker_wallet` | Maker wallet address, public on-chain (trades). |
| `taker_wallet` | Taker wallet address, public on-chain (trades). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

In this test `order_hash`, `fee_usd`, and `maker_wallet` were empty. Not every record has a value for them.

All parameters and fields: <https://everyinfra.com/en/polymarket-api/trades?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_en_fields_trades>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py markets --out markets.csv` | 2026-12-06 01:28 | 20 | $0.006806 |
| `python main.py events --out events.csv` | 2026-12-06 01:28 | 20 | $0.006806 |
| `python main.py trades "<market slug>" --out trades.csv` | 2026-12-06 01:28 | 50 | $0.006806 |

## 中文

本仓库用 Python 或 curl 读 Polymarket 公开数据：读预测市场列表、事件列表和某个市场的成交记录。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $6.81，失败不收费。这个平台全部 3 个接口：<https://everyinfra.com/polymarket-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/polymarket
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py markets --out markets.csv
python main.py events --out events.csv
python main.py trades "<市场 slug>" --out trades.csv
```

- `trades` 传市场的 slug、condition_id 或市场链接，用 `markets` 结果里的 `slug`；按成交时间从新到旧，一次最多 100 笔。
- `markets` 默认按累计成交额排序，`--status open` 只看还在交易的。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- `--pages N` 按 `next_page_token` 翻页，每页单独计费。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"polymarket","action":"markets","params":{}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`events`、`trades` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 市场列表 | `markets` | $6.81 |
| 事件列表 | `events` | $6.81 |
| 成交记录 | `trades` | $6.81 |

- 按调用次数计费，每次约 $0.0068。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `markets` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。
- `--pages` 翻的每一页单独计费。

### 全部接口和价格

这个平台线上共 3 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 市场列表 | `markets` | $6.81 |
| 事件列表 | `events` | $6.81 |
| 成交记录 | `trades` | $6.81 |

每个接口的参数和返回字段：<https://everyinfra.com/polymarket-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `markets`（市场列表）

| 字段 | 含义 |
|---|---|
| `id` | 市场或事件的 Polymarket ID（字符串）。 |
| `condition_id` | 市场在链上的 condition ID（0x 开头）；可作为 trades 的 market。 |
| `slug` | 市场或事件在 Polymarket 链接里的短名；市场 slug 可作为 trades 的 market。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `description` | 简介或描述，通常比 text 短。 |
| `status` | open（还在交易）或 closed（已结束）。 |
| `winning_outcome` | 已结算市场赢的那一边（如 Yes）；没结算时没有。 |
| `outcomes` | 可买的结果，每项 label、token_id、price（0–1 的价格，可读作市场给的概率；结算后赢的一边为 1）。 |
| `volume_usd` | 累计成交额，美元。 |
| `volume_7d_usd` | 近 7 天成交额，美元（markets）。 |
| `tags` | 标签列表；没有时没有这个字段。 |
| `event_id` | 所属事件 ID（markets）。 |
| `event_slug` | 所属事件短名（markets）。 |
| `event_title` | 所属事件标题（markets）。 |
| `image_url` | 图片链接。 |
| `start_at` | 开始时间，ISO 8601 UTC。 |
| `end_at` | 计划结束时间，ISO 8601 UTC。 |
| `closed_at` | 实际关闭时间，ISO 8601 UTC；没关闭时没有。 |
| `created_at` | 创建时间，格式同 posted_at。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/polymarket-api/markets?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_zh_fields_markets>

#### `events`（事件列表）

| 字段 | 含义 |
|---|---|
| `id` | 市场或事件的 Polymarket ID（字符串）。 |
| `slug` | 市场或事件在 Polymarket 链接里的短名；市场 slug 可作为 trades 的 market。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `description` | 简介或描述，通常比 text 短。 |
| `tags` | 标签列表；没有时没有这个字段。 |
| `status` | open（还在交易）或 closed（已结束）。 |
| `market_count` | 事件下的市场个数（events）。 |
| `resolution_source` | 事件写明的结算依据来源（events）。 |
| `image_url` | 图片链接。 |
| `start_at` | 开始时间，ISO 8601 UTC。 |
| `end_at` | 计划结束时间，ISO 8601 UTC。 |
| `created_at` | 创建时间，格式同 posted_at。 |
| `markets` | 事件下的市场（events，最多 10 个），每项 id、condition_id、slug、title、status、outcomes、volume_usd。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `liquidity_usd` | 当前挂单流动性，美元。 |

完整参数和字段：<https://everyinfra.com/polymarket-api/events?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_zh_fields_events>

#### `trades`（成交记录）

| 字段 | 含义 |
|---|---|
| `tx_hash` | 成交所在的链上交易哈希（trades）。 |
| `order_hash` | 成交对应的订单哈希（trades）。 |
| `side` | BUY 或 SELL（trades，挂单方视角）。 |
| `outcome` | 这笔成交买卖的是哪一边（trades），如 Yes 或球队名。 |
| `price` | 成交价，0–1（trades）。 |
| `shares` | 成交份数（trades）。 |
| `amount_usd` | 成交金额，美元（trades）。 |
| `fee_usd` | 手续费，美元（trades）。 |
| `traded_at` | 成交时间，ISO 8601 UTC（trades）。 |
| `market_slug` | 成交所在市场的 slug（trades）。 |
| `condition_id` | 市场在链上的 condition ID（0x 开头）；可作为 trades 的 market。 |
| `token_id` | 成交的结果代币 ID（trades）。 |
| `title` | 标题。 |
| `maker_wallet` | 挂单方钱包地址（链上公开）（trades）。 |
| `taker_wallet` | 吃单方钱包地址（链上公开）（trades）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

这次实测里 `order_hash`、`fee_usd`、`maker_wallet` 是空的，不是每条记录都有。

完整参数和字段：<https://everyinfra.com/polymarket-api/trades?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_zh_fields_trades>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py markets --out markets.csv` | 2026-12-06 01:28 | 20 | $0.006806 |
| `python main.py events --out events.csv` | 2026-12-06 01:28 | 20 | $0.006806 |
| `python main.py trades "<市场 slug>" --out trades.csv` | 2026-12-06 01:28 | 50 | $0.006806 |

`markets` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "253591",
  "title": "Will Donald Trump win the 2024 US Presidential Election?",
  "tags": "hillary clinton;Joe Biden;USA Election;michelle obama;chris christie;ron desantis;republican party;bernie sanders;kanye west;2024 us presidential election;nikki haley;democratic party;gavin newsom;us presidential election 2024;us elections;Elections;aoc;2024 election;robert f. kennedy jr.;2024 presidential election;vivek ramaswamy;elizabeth warren;kamala harris;All;potusbanner;Trump;Politics;US Election"
}
```
