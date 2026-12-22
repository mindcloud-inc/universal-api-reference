# Placekey Universal API Examples

These examples use the MindCloud API key and Placekey connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Placekey

Retrieves a Placekey for one location in Placekey.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placekey/actions/get-placekey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/placekey/actions/get-placekey/run', {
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
      "addressPlacekey": "string",
      "buildingPlacekey": "string",
      "confidenceScore": 1,
      "geocode": {},
      "normalizedAddress": "string",
      "placekey": "string",
      "queryId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Placekey action reference](actions/get-placekey.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/placekey/latest/actions/get-placekey).
