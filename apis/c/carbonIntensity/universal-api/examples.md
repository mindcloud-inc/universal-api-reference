# Carbon Intensity Universal API Examples

These examples use the MindCloud API key and Carbon Intensity connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Carbon Intensity

Retrieves current carbon intensity for Great Britain.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-current-carbon-intensity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-current-carbon-intensity/run', {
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
      "data": [
        {
          "from": "string",
          "intensity": {
            "actual": 1,
            "forecast": 1,
            "index": "string"
          },
          "to": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Current Carbon Intensity action reference](actions/get-current-carbon-intensity.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/carbonIntensity/latest/actions/get-current-carbon-intensity).
