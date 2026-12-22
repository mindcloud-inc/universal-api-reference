# Honeybadger Universal API Examples

These examples use the MindCloud API key and Honeybadger connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Ping Check-in

Reports a check-in to Honeybadger by ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeybadger/actions/ping-check-in/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "checkInId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeybadger/actions/ping-check-in/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "checkInId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Ping Check-in action reference](actions/ping-check-in.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/honeybadger/latest/actions/ping-check-in).
