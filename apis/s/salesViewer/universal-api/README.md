# <img src="https://images.mindcloud.co/apps/icons/sales-viewer_1773856250050.png" alt="SalesViewer logo" width="28" height="28"> SalesViewer: Universal API

SalesViewer is a website visitor intelligence platform that exposes a compact REST API for querying tracked visitor sessions and related website activity.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesViewer/latest
- **Category:** Marketing
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.salesviewer.com/
- **Vendor API docs:** https://salesviewer.github.io/salesviewer-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Sessions](actions/search-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesViewer/actions/search-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (2)

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Search Sessions](actions/search-sessions.md) | read | Finds sessions in SalesViewer by query parameters. |
| [Search Sessions by Form Data](actions/search-sessions-by-form-data.md) | read | Finds sessions in SalesViewer by form data. |

