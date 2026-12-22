# Open-Elevation Universal API Examples

These examples use the MindCloud API key and Open-Elevation connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Look Up Elevation

Retrieves elevations from Open-Elevation for coordinates in the query string.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openElevation/actions/look-up-elevation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locations": "41.161758,-8.583933"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openElevation/actions/look-up-elevation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locations": "41.161758,-8.583933"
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
      "elevation": 1,
      "latitude": 1,
      "longitude": 1
    }
  ],
  "meta": {}
}
```

See the full [Look Up Elevation action reference](actions/look-up-elevation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openElevation/latest/actions/look-up-elevation).
