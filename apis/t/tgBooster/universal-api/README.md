# <img src="https://images.mindcloud.co/apps/icons/tg-booster_1776453229642.png" alt="TgBooster logo" width="28" height="28"> TgBooster: Universal API

Manage Telegram Ads cabinets, campaigns, and reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tgBooster/latest
- **Category:** Marketing / Advertising
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tgbooster.ru
- **Vendor API docs:** https://tgbooster.gitbook.io/tgbooster/api/api-metody

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Cabinets](actions/list-cabinets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tgBooster/actions/list-cabinets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Ad Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from a specific TgBooster cabinet. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reports](actions/get-reports.md) | read | Retrieves custom campaign reports from a TgBooster cabinet. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Cabinets](actions/list-cabinets.md) | read | Retrieves Telegram Ads cabinets from TgBooster. |

