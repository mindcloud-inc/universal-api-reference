# <img src="https://images.mindcloud.co/apps/icons/u-rldev_1777924218604.png" alt="URL.dev logo" width="28" height="28"> URL.dev: Universal API

Use hosted tools through APIs and MCP servers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uRLdev/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://superuser.app
- **Vendor API docs:** https://docs.superuser.app/readme.md

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Weather](actions/get-current-weather.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uRLdev/actions/get-current-weather/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": "37.7749",
    "longitude": "-122.4194"
  }
}'
```

## Actions (1)

### Current Weather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Weather](actions/get-current-weather.md) | read | Retrieves current weather for coordinates from URL.dev. |

