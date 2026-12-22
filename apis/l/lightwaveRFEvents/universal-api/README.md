# <img src="https://images.mindcloud.co/apps/icons/favicon-lightwaverf-com-48x48_1777315429582.png" alt="LightwaveRF Events logo" width="28" height="28"> LightwaveRF Events: Universal API

Access LightwaveRF Smart Series event webhook subscriptions and event-related API resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lightwaveRFEvents/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lightwaverf.com
- **Vendor API docs:** https://support.lightwaverf.com/knowledge/link-plus-smart-series-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFEvents/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves registered event webhook subscriptions from LightwaveRF Events. |

