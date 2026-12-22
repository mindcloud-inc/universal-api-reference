# <img src="https://images.mindcloud.co/apps/icons/rick-and-morty_1785420669825.png" alt="Rick and Morty logo" width="28" height="28"> Rick and Morty: Universal API

Public read-only wrapper for The Rick and Morty API, exposing characters, locations, and episodes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rickAndMorty/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rickandmortyapi.com/
- **Vendor API docs:** https://rickandmortyapi.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Character](actions/get-character.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rickAndMorty/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (6)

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

