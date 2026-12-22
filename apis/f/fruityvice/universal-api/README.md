# <img src="https://images.mindcloud.co/apps/icons/fruityvice_1785420750484.png" alt="Fruityvice logo" width="28" height="28"> Fruityvice: Universal API

Retrieve botanical and nutritional data for fruits, measured per 100 grams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fruityvice/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fruityvice.com/
- **Vendor API docs:** https://www.fruityvice.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get fruit by ID](actions/get-fruit-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fruityvice/actions/get-fruit-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (3)

### Fruit

| Action | Operation | Description |
| --- | --- | --- |
| [Get fruit by ID](actions/get-fruit-by-id.md) | read |  |
| [Get fruit by name](actions/get-fruit-by-name.md) | read |  |
| [List fruits](actions/list-fruits.md) | read |  |

