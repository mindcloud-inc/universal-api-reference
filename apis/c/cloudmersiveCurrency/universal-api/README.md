# <img src="https://images.mindcloud.co/apps/icons/cloudmersive-icon_1777994515710.png" alt="Cloudmersive Currency logo" width="28" height="28"> Cloudmersive Currency: Universal API

Retrieve Cloudmersive currency exchange rates, list supported currencies, and convert prices between currency pairs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudmersiveCurrency/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudmersive.com/currency-api
- **Vendor API docs:** https://api.cloudmersive.com/docs/currency.asp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Available Currencies](actions/list-available-currencies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveCurrency/actions/list-available-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Available Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Currencies](actions/list-available-currencies.md) | read | Retrieves available currencies from Cloudmersive Currency. |

### Converted Currency Result

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Currency](actions/convert-currency.md) | read | Converts a currency amount in Cloudmersive Currency. |

### Exchange Rate Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exchange Rate](actions/get-exchange-rate.md) | read | Retrieves an exchange rate from Cloudmersive Currency. |

