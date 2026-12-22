# <img src="https://images.mindcloud.co/apps/icons/s-tapi_1785363431221.png" alt="STAPI logo" width="28" height="28"> STAPI: Universal API

Explore Star Trek characters, episodes, places, spacecraft, and media

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sTAPI/latest
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stapi.co
- **Vendor API docs:** https://stapi.co/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Character](actions/get-character.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

## Actions (8)

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character](actions/get-character.md) | read |  |
| [Search Characters](actions/search-characters.md) | read |  |

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode](actions/get-episode.md) | read |  |
| [Search Episodes](actions/search-episodes.md) | read |  |

### Performer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Performer](actions/get-performer.md) | read |  |
| [Search Performers](actions/search-performers.md) | read |  |

### Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Series](actions/get-series.md) | read |  |
| [Search Series](actions/search-series.md) | read |  |

