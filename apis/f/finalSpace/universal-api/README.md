# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423471289.png" alt="Final Space logo" width="28" height="28"> Final Space: Universal API

Final Space through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/finalSpace/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Character](actions/get-character.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (7)

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character](actions/get-character.md) | read |  |
| [List Characters](actions/list-characters.md) | read |  |

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode](actions/get-episode.md) | read |  |
| [List Episodes](actions/list-episodes.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [List Quotes](actions/list-quotes.md) | read |  |

