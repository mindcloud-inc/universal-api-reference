# <img src="https://images.mindcloud.co/apps/icons/coin-market-cap_1775845455408.png" alt="CoinMarketCap logo" width="28" height="28"> CoinMarketCap: Universal API

Access CoinMarketCap Pro market, cryptocurrency, exchange, and sentiment data through the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coinMarketCap/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://coinmarketcap.com
- **Vendor API docs:** https://coinmarketcap.com/api/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Key Info](actions/get-api-key-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-api-key-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key Info](actions/get-api-key-info.md) | read | Retrieves API key usage and plan details from CoinMarketCap. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cryptocurrency Categories](actions/get-cryptocurrency-categories.md) | read | Retrieves cryptocurrency categories from CoinMarketCap. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exchange Map](actions/get-exchange-map.md) | read | Retrieves exchange IDs and slugs from CoinMarketCap. |
| [Get Exchange Market Pairs](actions/get-exchange-market-pairs.md) | read | Retrieves exchange market pairs from CoinMarketCap. |
| [Get Latest Exchange Listings](actions/get-latest-exchange-listings.md) | read | Retrieves latest exchange listings from CoinMarketCap. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cryptocurrency Gainers and Losers](actions/get-cryptocurrency-gainers-and-losers.md) | read | Retrieves cryptocurrency gainers and losers from CoinMarketCap. |
| [Get Cryptocurrency Info](actions/get-cryptocurrency-info.md) | read | Retrieves cryptocurrency metadata from CoinMarketCap. |
| [Get Cryptocurrency Map](actions/get-cryptocurrency-map.md) | read | Retrieves cryptocurrency IDs and symbols from CoinMarketCap. |
| [Get Cryptocurrency Market Pairs](actions/get-cryptocurrency-market-pairs.md) | read | Retrieves cryptocurrency market pairs from CoinMarketCap. |
| [Get Latest Cryptocurrency Listings](actions/get-latest-cryptocurrency-listings.md) | read | Retrieves latest cryptocurrency listings from CoinMarketCap. |
| [Get Latest Trending Cryptocurrencies](actions/get-latest-trending-cryptocurrencies.md) | read | Retrieves latest trending cryptocurrencies from CoinMarketCap. |
| [Get Most Visited Cryptocurrencies](actions/get-most-visited-cryptocurrencies.md) | read | Retrieves most visited cryptocurrencies from CoinMarketCap. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cryptocurrency Price Performance Stats](actions/get-cryptocurrency-price-performance-stats.md) | read | Retrieves cryptocurrency price performance stats from CoinMarketCap. |
| [Get Historical CMC100 Index](actions/get-historical-cmc100-index.md) | read | Retrieves historical CMC100 index values from CoinMarketCap. |
| [Get Historical Fear and Greed Index](actions/get-historical-fear-and-greed-index.md) | read | Retrieves historical fear and greed index values from CoinMarketCap. |
| [Get Historical Global Metrics](actions/get-historical-global-metrics.md) | read | Retrieves historical global crypto market metrics from CoinMarketCap. |
| [Get Latest CMC100 Index](actions/get-latest-cmc100-index.md) | read | Retrieves the latest CMC100 index value from CoinMarketCap. |
| [Get Latest Fear and Greed Index](actions/get-latest-fear-and-greed-index.md) | read | Retrieves the latest fear and greed index from CoinMarketCap. |
| [Get Latest Global Metrics](actions/get-latest-global-metrics.md) | read | Retrieves latest global crypto market metrics from CoinMarketCap. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Price](actions/convert-price.md) | read | Converts amounts between currencies using CoinMarketCap pricing. |
| [Get Historical Cryptocurrency OHLCV](actions/get-historical-cryptocurrency-ohlcv.md) | read | Retrieves historical cryptocurrency OHLCV data from CoinMarketCap. |
| [Get Historical Cryptocurrency Quotes](actions/get-historical-cryptocurrency-quotes.md) | read | Retrieves historical cryptocurrency quotes from CoinMarketCap. |
| [Get Latest Cryptocurrency OHLCV](actions/get-latest-cryptocurrency-ohlcv.md) | read | Retrieves latest cryptocurrency OHLCV data from CoinMarketCap. |
| [Get Latest Cryptocurrency Quotes](actions/get-latest-cryptocurrency-quotes.md) | read | Retrieves latest cryptocurrency quotes from CoinMarketCap. |

