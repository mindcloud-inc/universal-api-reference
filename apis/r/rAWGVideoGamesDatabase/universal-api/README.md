# <img src="https://images.mindcloud.co/apps/icons/favicon-rawg-io-48x48_1775760965954.png" alt="RAWG Video Games Database logo" width="28" height="28"> RAWG Video Games Database: Universal API

Browse RAWG video game data, including games, platforms, stores, genres, tags, creators, developers, publishers, screenshots, trailers, achievements, and related media.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rAWGVideoGamesDatabase/latest
- **Category:** IT Operations / Database
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rawg.io/
- **Vendor API docs:** https://rawg.io/apidocs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Games](actions/list-games.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAWGVideoGamesDatabase/actions/list-games/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (1)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Games](actions/list-games.md) | read | Retrieves games from RAWG Video Games Database. |

