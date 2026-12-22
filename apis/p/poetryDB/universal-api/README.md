# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423680396.png" alt="PoetryDB logo" width="28" height="28"> PoetryDB: Universal API

PoetryDB through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/poetryDB/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Poems by Author](actions/get-poems-by-author.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poetryDB/actions/get-poems-by-author/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "author": "string"
  }
}'
```

## Actions (6)

### Author Discovery

| Action | Operation | Description |
| --- | --- | --- |
| [List Authors](actions/list-authors.md) | read |  |

### Poem

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poems by Author](actions/get-poems-by-author.md) | read |  |
| [Get Poems by Title](actions/get-poems-by-title.md) | read |  |
| [Get Random Poem](actions/get-random-poem.md) | read |  |
| [Get Random Poems](actions/get-random-poems.md) | read |  |

### Title Discovery

| Action | Operation | Description |
| --- | --- | --- |
| [List Titles](actions/list-titles.md) | read |  |

