# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423667345.png" alt="Open Notify logo" width="28" height="28"> Open Notify: Universal API

Open Notify through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openNotify/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current ISS Position](actions/get-current-iss-position.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-current-iss-position/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Iss Position

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current ISS Position](actions/get-current-iss-position.md) | read |  |

### Space Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get People Currently in Space](actions/get-people-currently-in-space.md) | read |  |

