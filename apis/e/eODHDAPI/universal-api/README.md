# <img src="https://images.mindcloud.co/apps/icons/e-odhdapi_1776261536114.png" alt="EODHD logo" width="28" height="28"> EODHD: Universal API

Financial market data APIs for EOD prices, live quotes, fundamentals, corporate actions, calendars, news, screeners, technical indicators, macro indicators, and exchange reference data from EODHD.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eODHDAPI/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eodhd.com
- **Vendor API docs:** https://eodhd.com/financial-apis/quick-start-with-our-financial-data-apis/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Supported Exchanges](actions/list-supported-exchanges.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-supported-exchanges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Analyst Ratings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analyst Ratings](actions/get-analyst-ratings.md) | read | Retrieves analyst ratings for a symbol from EODHD API. |

### Balance Sheet Fundamentals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance Sheet Fundamentals](actions/get-balance-sheet-fundamentals.md) | read | Retrieves balance sheet fundamentals for a symbol from EODHD API. |

### Cash Flow Fundamentals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cash Flow Fundamentals](actions/get-cash-flow-fundamentals.md) | read | Retrieves cash flow fundamentals for a symbol from EODHD API. |

### Crypto Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Crypto Symbols](actions/list-supported-crypto-symbols.md) | read | Retrieves supported cryptocurrency symbols from EODHD API. |

### Delisted Exchange Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Delisted Exchange Symbols](actions/list-delisted-exchange-symbols.md) | read | Retrieves delisted symbols for an exchange from EODHD API. |

### Dividend

| Action | Operation | Description |
| --- | --- | --- |
| [List Historical Dividends](actions/list-historical-dividends.md) | read | Retrieves historical dividends for a symbol from EODHD API. |

### Dividends Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Dividends Calendar](actions/list-dividends-calendar.md) | read | Retrieves dividend calendar events from EODHD API. |

### Earnings Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Earnings Calendar](actions/list-earnings-calendar.md) | read | Retrieves earnings calendar events from EODHD API. |

### Earnings Fundamentals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Earnings Fundamentals](actions/get-earnings-fundamentals.md) | read | Retrieves earnings fundamentals for a symbol from EODHD API. |

### Earnings Trend

| Action | Operation | Description |
| --- | --- | --- |
| [List Earnings Trends](actions/list-earnings-trends.md) | read | Retrieves earnings trends for symbols from EODHD API. |

### Economic Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Economic Events](actions/list-economic-events.md) | read | Retrieves economic events from EODHD API. |

### Eod Historical Price

| Action | Operation | Description |
| --- | --- | --- |
| [List EOD Historical Prices](actions/list-eod-historical-prices.md) | read | Retrieves end-of-day historical prices for a symbol from EODHD API. |

### Exchange

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Exchanges](actions/list-supported-exchanges.md) | read | Retrieves supported exchanges from EODHD API. |

### Exchange Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exchange Details](actions/get-exchange-details.md) | read | Retrieves trading hours and holidays for an exchange from EODHD API. |

### Exchange Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Exchange Symbols](actions/list-exchange-symbols.md) | read | Retrieves symbols for an exchange from EODHD API. |

### Financial News

| Action | Operation | Description |
| --- | --- | --- |
| [List Financial News](actions/list-financial-news.md) | read | Retrieves financial news for symbols or tags from EODHD API. |

### Forex Pair

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Forex Pairs](actions/list-supported-forex-pairs.md) | read | Retrieves supported forex pairs from EODHD API. |

### Fundamental Highlights

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fundamental Highlights](actions/get-fundamental-highlights.md) | read | Retrieves fundamental highlights for a symbol from EODHD API. |

### Fundamentals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Full Fundamentals](actions/get-full-fundamentals.md) | read | Retrieves full fundamentals for a symbol from EODHD API. |

### General Fundamentals

| Action | Operation | Description |
| --- | --- | --- |
| [Get General Fundamentals](actions/get-general-fundamentals.md) | read | Retrieves general fundamentals for a symbol from EODHD API. |

### Historical Index Constituent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Index Constituents](actions/get-historical-index-constituents.md) | read | Retrieves historical index constituents from EODHD API. |

### Historical Market Cap

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Market Cap](actions/get-historical-market-cap.md) | read | Retrieves historical market capitalization for a symbol from EODHD API. |

### Holders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Holders](actions/get-holders.md) | read | Retrieves holder data for a symbol from EODHD API. |

### Income Statement Fundamentals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Income Statement Fundamentals](actions/get-income-statement-fundamentals.md) | read | Retrieves income statement fundamentals for a symbol from EODHD API. |

### Instrument Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Instruments](actions/search-instruments.md) | read | Finds instruments in EODHD API by keyword. |

### Intraday Price

| Action | Operation | Description |
| --- | --- | --- |
| [List Intraday Prices](actions/list-intraday-prices.md) | read | Retrieves intraday prices for a symbol from EODHD API. |

### Ipo Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List IPO Calendar](actions/list-ipo-calendar.md) | read | Retrieves IPO calendar events from EODHD API. |

### Latest Eod Close

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest EOD Close](actions/get-latest-eod-close.md) | read | Retrieves the latest end-of-day close for a symbol from EODHD API. |

### Macro Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Macro Indicator](actions/get-macro-indicator.md) | read | Retrieves a macroeconomic indicator by country from EODHD API. |

### News Sentiment

| Action | Operation | Description |
| --- | --- | --- |
| [Get News Sentiment](actions/get-news-sentiment.md) | read | Retrieves news sentiment for a symbol from EODHD API. |

### News Word Weights

| Action | Operation | Description |
| --- | --- | --- |
| [Get News Word Weights](actions/get-news-word-weights.md) | read | Retrieves news word weights for a symbol from EODHD API. |

### Real-time Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Real-Time Quote](actions/get-real-time-quote.md) | read | Retrieves a real-time quote for a symbol from EODHD API. |

### Share Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Share Statistics](actions/get-share-statistics.md) | read | Retrieves share statistics for a symbol from EODHD API. |

### Split

| Action | Operation | Description |
| --- | --- | --- |
| [List Historical Splits](actions/list-historical-splits.md) | read | Retrieves historical splits for a symbol from EODHD API. |

### Splits Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Splits Calendar](actions/list-splits-calendar.md) | read | Retrieves stock split calendar events from EODHD API. |

### Stock Screener Result

| Action | Operation | Description |
| --- | --- | --- |
| [Screen Stocks](actions/screen-stocks.md) | read | Finds stocks in EODHD API using screener filters. |

### Symbol Change

| Action | Operation | Description |
| --- | --- | --- |
| [List Symbol Change History](actions/list-symbol-change-history.md) | read | Retrieves stock symbol change history from EODHD API. |

### Technical Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Technical Indicator](actions/get-technical-indicator.md) | read | Retrieves a technical indicator for a symbol from EODHD API. |

### Us Real-time Quote

| Action | Operation | Description |
| --- | --- | --- |
| [List US Real-Time Quotes](actions/list-us-real-time-quotes.md) | read | Retrieves real-time quotes for US symbols from EODHD API. |

### Valuation Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Valuation Metrics](actions/get-valuation-metrics.md) | read | Retrieves valuation metrics for a symbol from EODHD API. |

