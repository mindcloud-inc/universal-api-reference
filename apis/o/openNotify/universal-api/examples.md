# Open Notify Universal API Examples

These examples use the MindCloud API key and Open Notify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current ISS Position



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-current-iss-position/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openNotify/actions/get-current-iss-position/run', {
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
      "iss_position": {},
      "message": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Current ISS Position action reference](actions/get-current-iss-position.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openNotify/latest/actions/get-current-iss-position).
