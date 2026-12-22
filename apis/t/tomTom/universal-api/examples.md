# TomTom Universal API Examples

These examples use the MindCloud API key and TomTom connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List POI Categories

Retrieves available POI categories from TomTom.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomTom/actions/list-poi-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomTom/actions/list-poi-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "childCategoryIds": [
        1
      ],
      "id": 1,
      "name": "Ava Chen",
      "synonyms": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [List POI Categories action reference](actions/list-poi-categories.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tomTom/latest/actions/list-poi-categories).
