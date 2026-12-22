# LogMeIn Universal API Examples

These examples use the MindCloud API key and LogMeIn connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Settings

Retrieves knowledge base user settings from LogMeIn.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/get-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/get-user-settings/run', {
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
      "email": "ava@example.com",
      "id": "string",
      "language": "string",
      "name": "Ava Chen",
      "timezone": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Settings action reference](actions/get-user-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/logMeIn/latest/actions/get-user-settings).

## Acknowledge Alerts

Updates alerts by acknowledging them in LogMeIn.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/acknowledge-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "acknowledgeData[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/acknowledge-alerts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "acknowledgeData[]": [{}]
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
      "acknowledged": true,
      "alertId": "string",
      "deviceId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Acknowledge Alerts action reference](actions/acknowledge-alerts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/logMeIn/latest/actions/acknowledge-alerts).
