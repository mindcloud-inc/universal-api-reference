# <img src="https://images.mindcloud.co/apps/icons/currency-api_1774284877819.png" alt="CurrencyAPI logo" width="28" height="28"> CurrencyAPI: Universal API

Get exchange rates, convert amounts, and inspect currency metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/currencyAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://currencyapi.com
- **Vendor API docs:** https://currencyapi.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Status](actions/get-api-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currencyAPI/actions/get-api-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves supported currency definitions from CurrencyAPI. |

### Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Exchange Rates](actions/get-historical-exchange-rates.md) | read | Retrieves historical exchange rates from CurrencyAPI. |
| [Get Latest Exchange Rates](actions/get-latest-exchange-rates.md) | read | Retrieves latest exchange rates from CurrencyAPI. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Status](actions/get-api-status.md) | read | Retrieves current API quota status from CurrencyAPI. |

