# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423319126.png" alt="Bunnies.io logo" width="28" height="28"> Bunnies.io: Universal API

Read random bunny metadata and media from the public Bunnies.io API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bunniesio/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bunnies.io/
- **Vendor API docs:** https://bunnies.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Bunny](actions/get-random-bunny.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunniesio/actions/get-random-bunny/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "media": "0"
  }
}'
```

## Actions (2)

### Bunny

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Bunny](actions/get-random-bunny.md) | read |  |
| [Get Random Bunny Media](actions/get-random-bunny-media.md) | read |  |

