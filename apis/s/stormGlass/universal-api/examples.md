# Storm Glass Universal API Examples

These examples use the MindCloud API key and Storm Glass connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Astronomy

Retrieves astronomy data from Storm Glass.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-astronomy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "37.7749",
    "lng": "-122.4194"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-astronomy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": "37.7749",
      "lng": "-122.4194"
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
      "data": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Astronomy action reference](actions/get-astronomy.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stormGlass/latest/actions/get-astronomy).
