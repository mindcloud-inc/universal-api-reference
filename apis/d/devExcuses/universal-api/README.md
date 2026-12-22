# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423647989.png" alt="Dev Excuses logo" width="28" height="28"> Dev Excuses: Universal API

Retrieve a random developer excuse in the default English or documented French locale. Data is supplied by the Dev Excuses API project.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/devExcuses/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Developer Excuse](actions/get-random-developer-excuse.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devExcuses/actions/get-random-developer-excuse/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Developer Excuse

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Developer Excuse](actions/get-random-developer-excuse.md) | read |  |

