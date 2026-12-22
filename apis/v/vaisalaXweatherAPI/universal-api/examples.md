# Vaisala Xweather Universal API Examples

These examples use the MindCloud API key and Vaisala Xweather connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Place

Retrieves place details from Vaisala Xweather API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "seattle,wa"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-place/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "seattle,wa"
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
      "loc": {},
      "place": {},
      "profile": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Place action reference](actions/get-place.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vaisalaXweatherAPI/latest/actions/get-place).
