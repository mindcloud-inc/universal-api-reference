# Spoonacular Food Universal API Examples

These examples use the MindCloud API key and Spoonacular Food connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Recipes

Finds recipes in Spoonacular Food by keyword.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/search-recipes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/search-recipes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "image": "string",
      "imageType": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Recipes action reference](actions/search-recipes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/spoonacularFood/latest/actions/search-recipes).
