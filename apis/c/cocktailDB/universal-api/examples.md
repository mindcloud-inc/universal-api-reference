# CocktailDB Universal API Examples

These examples use the MindCloud API key and CocktailDB connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Filter Cocktails by Alcoholic Status



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cocktailDB/actions/filter-cocktails-by-alcoholic-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "alcoholicStatus": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cocktailDB/actions/filter-cocktails-by-alcoholic-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "alcoholicStatus": "string"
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
      "drinks": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Filter Cocktails by Alcoholic Status action reference](actions/filter-cocktails-by-alcoholic-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cocktailDB/latest/actions/filter-cocktails-by-alcoholic-status).
