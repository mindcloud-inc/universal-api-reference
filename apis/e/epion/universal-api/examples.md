# Epion Universal API Examples

These examples use the MindCloud API key and Epion connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Current Measurements

Retrieves current device measurements from Epion.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epion/actions/list-current-measurements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epion/actions/list-current-measurements/run', {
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
      "co2": 1,
      "deviceId": "string",
      "deviceName": "Ava Chen",
      "fwVersion": "string",
      "humidity": 1,
      "pressure": 1,
      "temperature": 1
    }
  ],
  "meta": {}
}
```

See the full [List Current Measurements action reference](actions/list-current-measurements.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/epion/latest/actions/list-current-measurements).
