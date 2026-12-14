# Finance Data API

[English](#english) · [中文](#中文)

## English

Read public data from 3 platforms with Python or curl. Each platform has its own folder that runs on its own. You need one EveryInfra API key and no platform account or cookie.

| Platform | What the example reads | Per 1,000 calls | All endpoints |
|---|---|---|---|
| [Yahoo Finance](yahoo-finance/) | Look up a ticker's quote and fundamentals, price history, financial statements, news, and analyst ratings | $1.39 | [10](https://everyinfra.com/en/yahoo-finance-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_en_table) |
| [Polymarket](polymarket/) | List prediction markets and events and read a market's recent trades | $6.81 | [3](https://everyinfra.com/en/polymarket-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_en_table) |
| [Crypto Market Data](crypto-market/) | Read token prices and price history, the market-cap ranking, and token unlock schedules | $1.39 to $9.60 | [5](https://everyinfra.com/en/crypto-market-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_en_table) |

The last column is the number of live endpoints for that platform, 18 in total.

### Quick start

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/yahoo-finance
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py quote AAPL
```

For another platform, go to its folder. The commands are in that folder's README. Create the API key in the console: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=en_quickstart#quickstart>

### Claude and Cursor (MCP)

The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. EveryInfra runs the server, so you install no local program.

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter <https://api.everyinfra.com/mcp/all>, sign in to EveryInfra when asked, and allow access. You do not need to enter a key. Full steps: <https://everyinfra.com/en/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=en_mcp>

### Price

Billing is per call, with no monthly fee. Failed calls are not charged. A few endpoints count "this item does not exist" as one call, and the platform's README says so. Prices: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=en_pricing>

Follow applicable law and each platform's terms when you use the data. When you use personal information such as nicknames and avatars, keep only the fields you need.

## 中文

3 个平台的公开数据，用 Python 或 curl 读。每个平台一个目录，能单独运行。只需一把 EveryInfra API Key，不用平台账号和 Cookie。

| 平台 | 示例里有什么 | 每千次 | 全部接口 |
|---|---|---|---|
| [雅虎财经](yahoo-finance/) | 按代码查股票报价和基本面、历史行情、财务报表、个股新闻和分析师评级 | $1.39 | [10](https://everyinfra.com/yahoo-finance-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=yahoo_finance_zh_table) |
| [Polymarket](polymarket/) | 读预测市场列表、事件列表和某个市场的成交记录 | $6.81 | [3](https://everyinfra.com/polymarket-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=polymarket_zh_table) |
| [加密行情](crypto-market/) | 读代币价格和历史价格、市值排行和代币解锁时间表 | $1.39 到 $9.60 | [5](https://everyinfra.com/crypto-market-api?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=crypto_market_zh_table) |

「全部接口」一列是这个平台在线上一共有多少个接口，这 3 个平台合计 18 个。

### 快速开始

```bash
git clone https://github.com/everyinfra/finance-data-api.git
cd finance-data-api/yahoo-finance
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py quote AAPL
```

换平台就进另一个目录，命令写在那个目录的 README 里。API Key 在控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=zh_quickstart#quickstart>

### 接进 Claude、Cursor（MCP）

远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key；服务器由 EveryInfra 运行，不用装本地程序。

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读 `mcp.json` 的客户端（[examples/mcp.json](examples/mcp.json)）：

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Claude 网页版和桌面版的自定义连接器、ChatGPT 只能填网址：填 <https://api.everyinfra.com/mcp/all>，连接时登录 EveryInfra 并允许，不用填 Key。完整步骤见 <https://everyinfra.com/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=zh_mcp>

### 怎么收费

按调用次数计费，没有月费。失败的调用不收费。个别接口查到「内容不存在」也算一次调用，写在那个平台的 README 里。价格见 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=finance-data-api&utm_content=zh_pricing>

用数据时请遵守所在地法律和平台条款，用到昵称、头像等个人信息时只留业务用得上的字段。

## Updates

One data API test like the ones above, every day on Telegram: [t.me/everyinfra](https://t.me/everyinfra)

每天一条数据接口实测，发在 Telegram 频道：[t.me/everyinfra](https://t.me/everyinfra)

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com)
<!-- /company-info -->

## License

MIT
