# <img src="https://images.mindcloud.co/apps/icons/dext_1782742263269.png" alt="Dext logo" width="28" height="28"> Dext: Universal API

Manage clients and monitor document processing activity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dext/latest
- **Category:** Commerce / Accounting
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dext.com/
- **Vendor API docs:** https://help.dext.com/en/articles/272702-data-health-insights-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dext/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client](actions/get-client.md) | read | Retrieves detailed client information from Dext. |
| [List Clients](actions/list-clients.md) | read | Retrieves all accessible clients from Dext. |

### Client Activity Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Activity Stats](actions/get-client-activity-stats.md) | read | Retrieves client activity statistics from Dext. |

