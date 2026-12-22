# <img src="https://images.mindcloud.co/apps/icons/landrr-icon_1782393816316.png" alt="Landrr logo" width="28" height="28"> Landrr: Universal API

Build conversational campaigns and review captured leads

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/landrr/latest
- **Category:** Marketing
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getlandrr.com/
- **Vendor API docs:** https://landrrapp.io/api/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landrr/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaign records from Landrr. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Key](actions/verify-api-key.md) | read | Retrieves API key verification details from Landrr. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read | Retrieves lead records from Landrr. |

