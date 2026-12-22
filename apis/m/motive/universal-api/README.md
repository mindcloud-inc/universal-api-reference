# <img src="https://images.mindcloud.co/apps/icons/motive-app-logo_1786040116277.png" alt="Motive logo" width="28" height="28"> Motive: Universal API

Motive fleet management endpoints for the Kendall job-backed data pulls: assets, vehicles, users, driver performance events, scorecard summary, driver utilization, and vehicle utilization.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/motive/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gomotive.com/
- **Vendor API docs:** https://developer.gomotive.com/reference/getting-started-with-your-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/motive/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (7)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List assets](actions/list-assets.md) | read |  |
| [List driver performance events](actions/list-driver-performance-events.md) | read |  |
| [List driver utilization](actions/list-driver-utilization.md) | read |  |
| [List scorecard summaries](actions/list-scorecard-summaries.md) | read |  |
| [List users](actions/list-users.md) | read |  |
| [List vehicle utilization](actions/list-vehicle-utilization.md) | read |  |
| [List vehicles](actions/list-vehicles.md) | read |  |

