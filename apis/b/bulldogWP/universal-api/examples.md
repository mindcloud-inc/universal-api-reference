# Bulldog-WP Universal API Examples

These examples use the MindCloud API key and Bulldog-WP connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get session health

Retrieves session health from Bulldog-WP.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/device-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/device-health/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "string"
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
      "lastOnlineAt": "2026-05-07T12:00:00.000Z",
      "lastSyncAt": "2026-05-07T12:00:00.000Z",
      "lastSyncSeconds": 1,
      "ok": true,
      "operative": true,
      "queue": {},
      "status": "string",
      "subscription": "string",
      "synced": true,
      "uptime": 1
    }
  ],
  "meta": {}
}
```

See the full [Get session health action reference](actions/device-health.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bulldogWP/latest/actions/device-health).
