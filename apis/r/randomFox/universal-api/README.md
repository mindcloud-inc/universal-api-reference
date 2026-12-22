# <img src="https://images.mindcloud.co/apps/icons/random-fox_1785361474451.png" alt="RandomFox logo" width="28" height="28"> RandomFox: Universal API

Retrieve random fox-image URLs and their shareable RandomFox page links.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/randomFox/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://randomfox.ca/
- **Vendor API docs:** https://randomfox.ca/floof/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Fox](actions/get-random-fox.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomFox/actions/get-random-fox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Fox

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Fox](actions/get-random-fox.md) | read |  |
| [Get Random Foxes](actions/get-random-foxes.md) | read |  |

