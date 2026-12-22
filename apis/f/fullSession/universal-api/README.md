# <img src="https://images.mindcloud.co/apps/icons/full-session_1774908336795.png" alt="FullSession logo" width="28" height="28"> FullSession: Universal API

Replay sessions, analyze heatmaps, and understand website behavior

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fullSession/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fullsession.io
- **Vendor API docs:** https://help.fullsession.io/en/collections/14227501-apis-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Website Sessions](actions/list-website-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fullSession/actions/list-website-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string",
    "siteId": "string"
  }
}'
```

## Actions (1)

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [List Website Sessions](actions/list-website-sessions.md) | read | Retrieves website visitor sessions from FullSession. |

