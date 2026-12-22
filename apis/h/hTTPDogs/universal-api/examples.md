# HTTP Dogs Universal API Examples

These examples use the MindCloud API key and HTTP Dogs connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get HTTP Status Dog AVIF



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTTPDogs/actions/get-http-status-dog-avif/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "statusCode": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hTTPDogs/actions/get-http-status-dog-avif/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "statusCode": 1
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
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get HTTP Status Dog AVIF action reference](actions/get-http-status-dog-avif.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hTTPDogs/latest/actions/get-http-status-dog-avif).
