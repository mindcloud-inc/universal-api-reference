# <img src="https://images.mindcloud.co/apps/icons/coffee-api_1785420743786.png" alt="Coffee API logo" width="28" height="28"> Coffee API: Universal API

Get random coffee images and image URLs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coffeeAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://coffee.alexflipnote.dev/
- **Vendor API docs:** https://coffee.alexflipnote.dev/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Coffee Image](actions/get-random-coffee-image.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coffeeAPI/actions/get-random-coffee-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Coffee Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Coffee Image](actions/get-random-coffee-image.md) | read |  |
| [Get Random Coffee Image URL](actions/get-random-coffee-image-url.md) | read |  |

