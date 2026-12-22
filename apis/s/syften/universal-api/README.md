# <img src="https://images.mindcloud.co/apps/icons/images-9_1774539593899.png" alt="Syften logo" width="28" height="28"> Syften: Universal API

Monitor web mentions and manage keyword alerts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/syften/latest
- **Category:** Marketing
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://syften.com
- **Vendor API docs:** https://github.com/syften/syften-examples

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Info](actions/get-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syften/actions/get-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Info](actions/get-info.md) | read | Retrieves account details and plan information from Syften. |

### Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Filters](actions/list-filters.md) | read | Retrieves saved keyword filters from Syften. |
| [Set Filters](actions/set-filters.md) | update | Updates the saved filter list in Syften. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Items](actions/list-items.md) | read | Retrieves matching mention items from Syften. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settings](actions/get-settings.md) | read | Retrieves keyword alert settings from Syften. |

