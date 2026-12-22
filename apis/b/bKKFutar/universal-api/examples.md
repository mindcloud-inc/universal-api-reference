# BKK Futar Universal API Examples

These examples use the MindCloud API key and BKK Futar connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Bicycle Rental Stations

Retrieves bicycle rental stations from BKK Futar.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bKKFutar/actions/get-bicycle-rental-stations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bKKFutar/actions/get-bicycle-rental-stations/run', {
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
      "limitExceeded": true,
      "list": {
        "bikes": 1,
        "code": "string",
        "id": "string",
        "lat": 1,
        "lon": 1,
        "name": "Ava Chen",
        "type": "string"
      },
      "references": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Bicycle Rental Stations action reference](actions/get-bicycle-rental-stations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bKKFutar/latest/actions/get-bicycle-rental-stations).
