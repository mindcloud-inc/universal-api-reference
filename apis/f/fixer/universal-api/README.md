# <img src="https://images.mindcloud.co/apps/icons/favicon-fixer-io-48x48_1776260683459.png" alt="Fixer logo" width="28" height="28"> Fixer: Universal API

Get live and historical foreign exchange rates, convert amounts, and inspect currency metadata from Fixer.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fixer/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fixer.io
- **Vendor API docs:** https://fixer.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Supported Symbols](actions/list-supported-symbols.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fixer/actions/list-supported-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Currency Symbol

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Symbols](actions/list-supported-symbols.md) | read | Retrieves supported currency symbols from Fixer. |

### Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Amount](actions/convert-amount.md) | read | Converts an amount between currencies in Fixer. |
| [Get Historical Exchange Rates](actions/get-historical-exchange-rates.md) | read | Retrieves historical exchange rates from Fixer by date. |
| [Get Latest Exchange Rates](actions/get-latest-exchange-rates.md) | read | Retrieves latest exchange rates from Fixer. |
| [Get Time Series Rates](actions/get-time-series-rates.md) | read | Retrieves time-series exchange rates from Fixer. |

### Exchange Rate Fluctuation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fluctuation Rates](actions/get-fluctuation-rates.md) | read | Retrieves exchange rate fluctuations from Fixer. |

