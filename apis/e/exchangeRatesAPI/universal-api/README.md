# <img src="https://images.mindcloud.co/apps/icons/exchange-rates-api_1776795996375.png" alt="Exchange Rates API logo" width="28" height="28"> Exchange Rates API: Universal API

Exchange Rates API provides current, historical, conversion, time-series, fluctuation, and supported-currency exchange-rate data for more than 170 currencies.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/exchangeRatesAPI/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://exchangeratesapi.io
- **Vendor API docs:** https://exchangeratesapi.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Latest Rates](actions/get-latest-rates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exchangeRatesAPI/actions/get-latest-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Currency Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Currency](actions/convert-currency.md) | read | Converts an amount between currencies in Exchange Rates API. |

### Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Rates](actions/get-latest-rates.md) | read | Retrieves latest exchange rates from Exchange Rates API. |

### Exchange Rate Fluctuation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rate Fluctuations](actions/get-rate-fluctuations.md) | read | Retrieves exchange-rate fluctuations from Exchange Rates API. |

### Historical Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Rates](actions/get-historical-rates.md) | read | Retrieves historical exchange rates from Exchange Rates API. |

### Supported Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Symbols](actions/list-supported-symbols.md) | read | Retrieves supported currency symbols from Exchange Rates API. |

### Time Series Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Series Rates](actions/list-time-series-rates.md) | read | Retrieves time-series exchange rates from Exchange Rates API. |

