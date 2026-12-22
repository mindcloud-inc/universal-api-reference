# <img src="https://images.mindcloud.co/apps/icons/coincap-icon_1777052790575.png" alt="CoinCap logo" width="28" height="28"> CoinCap: Universal API

Real-time cryptocurrency market data from CoinCap API 3.0, including assets, exchanges, rates, markets, and historical pricing endpoints from the documented REST v3 contract.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coinCap/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://coincap.io
- **Vendor API docs:** https://pro.coincap.io/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assets](actions/list-assets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (10)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from CoinCap. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from CoinCap. |

### Exchange Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rate](actions/get-rate.md) | read | Retrieves a conversion rate from CoinCap. |
| [List Rates](actions/list-rates.md) | read | Retrieves conversion rates from CoinCap. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exchange](actions/get-exchange.md) | read | Retrieves an exchange from CoinCap. |
| [List Exchanges](actions/list-exchanges.md) | read | Retrieves exchanges from CoinCap. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset History](actions/get-asset-history.md) | read | Retrieves historical data for an asset from CoinCap. |
| [Get Asset Market Cap History](actions/get-asset-market-cap-history.md) | read | Retrieves market cap history for an asset from CoinCap. |
| [Get Asset Markets](actions/get-asset-markets.md) | read | Retrieves markets for an asset from CoinCap. |
| [List Markets](actions/list-markets.md) | read | Retrieves markets from CoinCap. |

