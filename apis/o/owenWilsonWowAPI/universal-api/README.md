# <img src="https://images.mindcloud.co/apps/icons/owen-wilson-wow-api_1785356814169.png" alt="Owen Wilson Wow API logo" width="28" height="28"> Owen Wilson Wow API: Universal API

Retrieve Owen Wilson wow records, chronological selections, and movie/director lists from the public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/owenWilsonWowAPI/latest
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://owen-wilson-wow-api.onrender.com/
- **Vendor API docs:** https://github.com/amamenko/owen-wilson-wow-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Ordered Wow](actions/get-ordered-wow.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/get-ordered-wow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "index": 1
  }
}'
```

## Actions (5)

### Director

| Action | Operation | Description |
| --- | --- | --- |
| [List Wow Directors](actions/list-wow-directors.md) | read |  |

### Movie

| Action | Operation | Description |
| --- | --- | --- |
| [List Wow Movies](actions/list-wow-movies.md) | read |  |

### Wow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ordered Wow](actions/get-ordered-wow.md) | read |  |
| [Get Ordered Wow Range](actions/get-ordered-wow-range.md) | read |  |
| [Get Random Wows](actions/get-random-wows.md) | read |  |

