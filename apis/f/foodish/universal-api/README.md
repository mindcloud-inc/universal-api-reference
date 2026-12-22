# <img src="https://images.mindcloud.co/apps/icons/foodish_1785427041260.png" alt="Foodish logo" width="28" height="28"> Foodish: Universal API

Foodish through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/foodish/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Food Image by Category](actions/get-food-image-by-category.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foodish/actions/get-food-image-by-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "string"
  }
}'
```

## Actions (2)

### Food Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Food Image by Category](actions/get-food-image-by-category.md) | read |  |
| [Get Random Food Image](actions/get-random-food-image.md) | read |  |

