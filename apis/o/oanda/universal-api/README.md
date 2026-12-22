# <img src="https://images.mindcloud.co/apps/icons/oanda_1775578750138.png" alt="Oanda logo" width="28" height="28"> Oanda: Universal API

Get OANDA Exchange Rates API datasets, currencies, historical rates, supported forwards, remaining quote usage, streams, and book snapshots.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oanda/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.oanda.com/foreign-exchange-data-services/en/exchange-rates-api/
- **Vendor API docs:** https://exchange-rates-api.oanda.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Remaining Quotes](actions/get-remaining-quotes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-remaining-quotes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ext": "json"
  }
}'
```

## Actions (13)

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves supported currency codes from Oanda. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves exchange-rate dataset details from Oanda. |

### Exchange Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregated Rates](actions/get-aggregated-rates.md) | read | Retrieves aggregated candle rates from Oanda. |
| [Get Candle Rate](actions/get-candle-rate.md) | read | Retrieves one daily candle rate from Oanda. |
| [Get Candle Series](actions/get-candle-series.md) | read | Retrieves daily candle rates from Oanda over a time range. |
| [Get Forward Rate](actions/get-forward-rate.md) | read | Retrieves forward rates from Oanda by tenor. |
| [Get Rates](actions/get-rates.md) | read | Retrieves exchange rates from Oanda for one base currency. |
| [Get Spot Rates](actions/get-spot-rates.md) | read | Retrieves spot exchange rates from Oanda. |
| [Get Supported Forwards](actions/get-supported-forwards.md) | read | Retrieves supported forward tenors from Oanda. |
| [Stream Rates](actions/stream-rates.md) | read | Streams live exchange rates from Oanda. |

### Order Book

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Book](actions/get-order-book.md) | read | Retrieves order book snapshots from Oanda. |

### Position Book

| Action | Operation | Description |
| --- | --- | --- |
| [Get Position Book](actions/get-position-book.md) | read | Retrieves position book snapshots from Oanda. |

### Usage Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Quotes](actions/get-remaining-quotes.md) | read | Retrieves remaining quote usage from Oanda. |

