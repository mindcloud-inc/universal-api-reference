# BodyGraph Universal API Examples

These examples use the MindCloud API key and BodyGraph connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Locations

Finds locations in BodyGraph by search term.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/search-locations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/search-locations/run', {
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
      "admin1": "string",
      "asciiname": "Ava Chen",
      "country": "string",
      "geo": "string",
      "timezone": "string",
      "tokens": [
        "string"
      ],
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Locations action reference](actions/search-locations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bodyGraph/latest/actions/search-locations).
