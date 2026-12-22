# Foodish Universal API Examples

These examples use the MindCloud API key and Foodish connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Food Image by Category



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

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/foodish/actions/get-food-image-by-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "string"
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
      "image": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Food Image by Category action reference](actions/get-food-image-by-category.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/foodish/latest/actions/get-food-image-by-category).
