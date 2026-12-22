# <img src="https://images.mindcloud.co/apps/icons/finnhub_1776201386738.png" alt="Finnhub logo" width="28" height="28"> Finnhub: Universal API

Access stock, forex, crypto, company fundamentals, news, calendars, and market data from Finnhub.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/finnhub/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://finnhub.io
- **Vendor API docs:** https://finnhub.io/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Stock Quote](actions/get-stock-quote.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-stock-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "e.g. AAPL"
  }
}'
```

## Actions (24)

### Basic Financial

| Action | Operation | Description |
| --- | --- | --- |
| [Get Basic Financials](actions/get-basic-financials.md) | read | Retrieves basic financials from Finnhub. |

### Company News

| Action | Operation | Description |
| --- | --- | --- |
| [List Company News](actions/list-company-news.md) | read | Retrieves company news from Finnhub. |

### Company Peer

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Peers](actions/list-company-peers.md) | read | Retrieves company peers from Finnhub. |

### Company Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Profile](actions/get-company-profile.md) | read | Retrieves a company profile from Finnhub. |

### Crypto Exchange

| Action | Operation | Description |
| --- | --- | --- |
| [List Crypto Exchanges](actions/list-crypto-exchanges.md) | read | Retrieves crypto exchanges from Finnhub. |

### Crypto Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Crypto Symbols](actions/list-crypto-symbols.md) | read | Retrieves crypto symbols from Finnhub. |

### Dividend

| Action | Operation | Description |
| --- | --- | --- |
| [List Dividends](actions/list-dividends.md) | read | Retrieves dividends from Finnhub. |

### Earnings Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Earnings Calendar](actions/list-earnings-calendar.md) | read | Retrieves the earnings calendar from Finnhub. |

### Earnings Surprise

| Action | Operation | Description |
| --- | --- | --- |
| [List Earnings Surprises](actions/list-earnings-surprises.md) | read | Retrieves earnings surprises from Finnhub. |

### Forex Exchange

| Action | Operation | Description |
| --- | --- | --- |
| [List Forex Exchanges](actions/list-forex-exchanges.md) | read | Retrieves forex exchanges from Finnhub. |

### Forex Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forex Rates](actions/get-forex-rates.md) | read | Retrieves forex rates from Finnhub. |

### Forex Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Forex Symbols](actions/list-forex-symbols.md) | read | Retrieves forex symbols from Finnhub. |

### Ipo Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List IPO Calendar](actions/list-ipo-calendar.md) | read | Retrieves the IPO calendar from Finnhub. |

### Market Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [List Market Holidays](actions/list-market-holidays.md) | read | Retrieves market holidays from Finnhub. |

### Market News

| Action | Operation | Description |
| --- | --- | --- |
| [Get Market News](actions/get-market-news.md) | read | Retrieves market news from Finnhub. |

### Market Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Market Status](actions/get-market-status.md) | read | Retrieves market status from Finnhub. |

### News Sentiment

| Action | Operation | Description |
| --- | --- | --- |
| [Get News Sentiment](actions/get-news-sentiment.md) | read | Retrieves news sentiment from Finnhub. |

### Price Target

| Action | Operation | Description |
| --- | --- | --- |
| [Get Price Target](actions/get-price-target.md) | read | Retrieves a price target from Finnhub. |

### Recommendation Trend

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recommendation Trends](actions/get-recommendation-trends.md) | read | Retrieves recommendation trends from Finnhub. |

### Stock Candle

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Candles](actions/get-stock-candles.md) | read | Retrieves stock candles from Finnhub. |

### Stock Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Quote](actions/get-stock-quote.md) | read | Retrieves a stock quote from Finnhub. |

### Stock Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Stock Symbols](actions/list-stock-symbols.md) | read | Retrieves stock symbols from Finnhub. |

### Stock Upgrade Downgrade

| Action | Operation | Description |
| --- | --- | --- |
| [List Stock Upgrades Downgrades](actions/list-stock-upgrades-downgrades.md) | read | Retrieves stock upgrades and downgrades from Finnhub. |

### Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [Search Symbols](actions/search-symbols.md) | read | Finds symbols in Finnhub by search text. |

