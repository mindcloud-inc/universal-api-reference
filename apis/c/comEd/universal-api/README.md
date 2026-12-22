# <img src="https://images.mindcloud.co/apps/icons/com-ed_1782741477391.png" alt="ComEd logo" width="28" height="28"> ComEd: Universal API

Track ComEd hourly and 5-minute electricity prices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/comEd/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hourlypricing.comed.com/
- **Vendor API docs:** https://hourlypricing.comed.com/hp-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Hour Average](actions/get-current-hour-average.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/comEd/actions/get-current-hour-average/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### 5-minute Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest 5-Minute Prices](actions/get-latest5-minute-prices.md) | read | Retrieves the latest 5-minute prices from ComEd. |
| [Get 5-Minute Prices By Time Range](actions/get5-minute-prices-by-time-range.md) | read | Retrieves 5-minute prices from ComEd for a time range. |

### Current Hour Average Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Hour Average](actions/get-current-hour-average.md) | read | Retrieves the current hour average price from ComEd. |

