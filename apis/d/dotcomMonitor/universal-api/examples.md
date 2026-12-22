# Dotcom Monitor Universal API Examples

These examples use the MindCloud API key and Dotcom Monitor connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Authenticate

Authenticates with Dotcom Monitor and starts a session.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotcomMonitor/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotcomMonitor/actions/authenticate/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Authenticate action reference](actions/authenticate.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dotcomMonitor/latest/actions/authenticate).

## Disable Alerts for Device

Disables alerts for a device in Dotcom Monitor temporarily.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotcomMonitor/actions/disable-alerts-for-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "alertSilenceMin": 1,
    "deviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotcomMonitor/actions/disable-alerts-for-device/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "alertSilenceMin": 1,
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
  "data": [],
  "meta": {}
}
```

See the full [Disable Alerts for Device action reference](actions/disable-alerts-for-device.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dotcomMonitor/latest/actions/disable-alerts-for-device).
