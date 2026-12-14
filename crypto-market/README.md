# Crypto Market Data API（加密行情 API）

[English](#english) · [中文](#中文)

## English

This repo reads public Crypto Market Data data with Python or curl. You can read token prices and price history, the market-cap ranking, and token unlock schedules. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 to $9.60 per 1,000 calls, and failed calls are not charged. All 5 capabilities: <https://everyinfra.com/en/crypto-market-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/crypto-market
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py ranking --out ranking.csv
python main.py price coingecko:bitcoin --out price.csv
python main.py chart coingecko:ethereum --out chart.csv
python main.py unlocks ARB --out unlocks.csv
```

- For `price` and `chart`, write the token as `coingecko:<coin id>` (for example coingecko:bitcoin) or `chain:contract address` (for example ethereum:0xdac17f958d2ee523a2206206994597c13d831ec7).
- `chart` returns the latest 30 daily price points by default; `--period` switches to 5m, 15m, 1h, 4h, 12h or 1w.
- For `unlocks`, pass a token symbol such as ARB, OP or APT; it returns the current month's unlock records by default.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"crypto_market","action":"token_ranking","params":{}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `token_price`, `token_chart`, and `tokenomics` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `token_ranking` | $9.60 |
| `token_price` | $1.39 |
| `token_chart` | $1.39 |
| `tokenomics` | $9.60 |

- Billing is per call, about $0.0014 to $0.0096 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `token_ranking` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.

### All endpoints and prices

5 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Token prices | `token_price` | $1.39 |
| Token price history | `token_chart` | $1.39 |
| Token ranking | `token_ranking` | $9.60 |
| Token unlock schedule | `tokenomics` | $9.60 |
| Token generation event status | `tge_status` | $9.60 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/crypto-market-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `token_ranking` (token ranking)

| Field | Meaning |
|---|---|
| `rank` | Position in this ranking, from 1 (token_ranking). |
| `symbol` | Token symbol, such as BTC or USDT. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `price_usd` | Price in US dollars. |
| `change_24h_pct` | 24-hour price change in percent (0.76 means +0.76%). |
| `market_cap_usd` | Circulating market cap in US dollars. |
| `volume_24h_usd` | 24-hour trading volume in US dollars. |
| `ath_usd` | All-time high price in US dollars. |
| `ath_at` | Time of the all-time high, ISO 8601 UTC. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/crypto-market-api/token_ranking?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_fields_token_ranking>

#### `token_price` (token prices)

| Field | Meaning |
|---|---|
| `token` | The token as written in the request (chain:contract-address or coingecko:id). |
| `symbol` | Token symbol, such as BTC or USDT. |
| `price_usd` | Price in US dollars. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/crypto-market-api/token_price?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_fields_token_price>

#### `token_chart` (token price history)

| Field | Meaning |
|---|---|
| `token` | The token as written in the request (chain:contract-address or coingecko:id). |
| `symbol` | Token symbol, such as BTC or USDT. |
| `price_usd` | Price in US dollars. |
| `price_at` | Time of this price, ISO 8601 UTC. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/crypto-market-api/token_chart?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_fields_token_chart>

#### `tokenomics` (token unlock schedule)

| Field | Meaning |
|---|---|
| `symbol` | Token symbol, such as BTC or USDT. |
| `date` | The day of this point (tokenomics), ISO 8601 UTC midnight. |
| `circulating_supply` | Circulating supply. |
| `total_supply` | Total supply. |
| `max_supply` | Maximum supply; absent for tokens without a cap. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/crypto-market-api/tokenomics?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_fields_tokenomics>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py ranking --out ranking.csv` | 2026-12-06 01:22 | 20 | $0.009597 |
| `python main.py price coingecko:bitcoin --out price.csv` | 2026-12-06 01:23 | 1 | $0.001389 |
| `python main.py chart coingecko:ethereum --out chart.csv` | 2026-12-06 01:23 | 30 | $0.001389 |
| `python main.py unlocks ARB --out unlocks.csv` | 2026-12-06 01:23 | 1 | $0.009597 |

## 中文

本仓库用 Python 或 curl 读加密行情公开数据：读代币价格和历史价格、市值排行和代币解锁时间表。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39 到 $9.60，失败不收费。这个平台全部 5 个接口：<https://everyinfra.com/crypto-market-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/crypto-market
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py ranking --out ranking.csv
python main.py price coingecko:bitcoin --out price.csv
python main.py chart coingecko:ethereum --out chart.csv
python main.py unlocks ARB --out unlocks.csv
```

- `price` 和 `chart` 的代币写成 `coingecko:<币的 id>`（如 coingecko:bitcoin），或 `链:合约地址`（如 ethereum:0xdac17f958d2ee523a2206206994597c13d831ec7）。
- `chart` 默认给最近 30 个日线价格点，`--period` 可换成 5m、15m、1h、4h、12h、1w。
- `unlocks` 传代币符号（如 ARB、OP、APT），默认给当月的解锁记录。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"crypto_market","action":"token_ranking","params":{}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`token_price`、`token_chart`、`tokenomics` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 代币排行 | `token_ranking` | $9.60 |
| 代币价格 | `token_price` | $1.39 |
| 代币历史价格 | `token_chart` | $1.39 |
| 代币解锁时间表 | `tokenomics` | $9.60 |

- 按调用次数计费，每次约 $0.0014 到 $0.0096。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `token_ranking` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。

### 全部接口和价格

这个平台线上共 5 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 代币价格 | `token_price` | $1.39 |
| 代币历史价格 | `token_chart` | $1.39 |
| 代币排行 | `token_ranking` | $9.60 |
| 代币解锁时间表 | `tokenomics` | $9.60 |
| 代币生成事件状态 | `tge_status` | $9.60 |

每个接口的参数和返回字段：<https://everyinfra.com/crypto-market-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `token_ranking`（代币排行）

| 字段 | 含义 |
|---|---|
| `rank` | 在这次排行里的名次，从 1 开始（token_ranking）。 |
| `symbol` | 代币符号（如 BTC、USDT）。 |
| `name` | 名称。 |
| `price_usd` | 价格，美元。 |
| `change_24h_pct` | 24 小时涨跌幅，百分比（0.76 即 +0.76%）。 |
| `market_cap_usd` | 流通市值，美元。 |
| `volume_24h_usd` | 24 小时成交额，美元。 |
| `ath_usd` | 历史最高价，美元。 |
| `ath_at` | 历史最高价时间，ISO 8601 UTC。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/crypto-market-api/token_ranking?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_fields_token_ranking>

#### `token_price`（代币价格）

| 字段 | 含义 |
|---|---|
| `token` | 请求里的代币写法（链:合约地址 或 coingecko:id），和请求一致。 |
| `symbol` | 代币符号（如 BTC、USDT）。 |
| `price_usd` | 价格，美元。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/crypto-market-api/token_price?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_fields_token_price>

#### `token_chart`（代币历史价格）

| 字段 | 含义 |
|---|---|
| `token` | 请求里的代币写法（链:合约地址 或 coingecko:id），和请求一致。 |
| `symbol` | 代币符号（如 BTC、USDT）。 |
| `price_usd` | 价格，美元。 |
| `price_at` | 这个价格的时间，ISO 8601 UTC。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/crypto-market-api/token_chart?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_fields_token_chart>

#### `tokenomics`（代币解锁时间表）

| 字段 | 含义 |
|---|---|
| `symbol` | 代币符号（如 BTC、USDT）。 |
| `date` | 这一天（tokenomics，ISO 8601 UTC 当天零点）。 |
| `circulating_supply` | 流通量。 |
| `total_supply` | 总供应量。 |
| `max_supply` | 最大供应量；没有上限的代币没有这个字段。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/crypto-market-api/tokenomics?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_fields_tokenomics>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py ranking --out ranking.csv` | 2026-12-06 01:22 | 20 | $0.009597 |
| `python main.py price coingecko:bitcoin --out price.csv` | 2026-12-06 01:23 | 1 | $0.001389 |
| `python main.py chart coingecko:ethereum --out chart.csv` | 2026-12-06 01:23 | 30 | $0.001389 |
| `python main.py unlocks ARB --out unlocks.csv` | 2026-12-06 01:23 | 1 | $0.009597 |

`token_ranking` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{}
```
