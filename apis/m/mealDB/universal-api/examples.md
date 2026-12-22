# MealDB Universal API Examples

These examples use the MindCloud API key and MealDB connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Filter Meals by Area



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/filter-meals-by-area/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "area": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/filter-meals-by-area/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "area": "string"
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
      "meals": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Filter Meals by Area action reference](actions/filter-meals-by-area.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mealDB/latest/actions/filter-meals-by-area).
