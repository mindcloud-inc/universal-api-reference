# UptimeRobot Universal API Examples

These examples use the MindCloud API key and UptimeRobot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Details

Retrieves account details and monitor counts from UptimeRobot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-account-details/run', {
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
      "account": {},
      "stat": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Account Details action reference](actions/get-account-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uptimeRobot/latest/actions/get-account-details).

## Create Maintenance Window

Creates a new maintenance window in UptimeRobot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/create-maintenance-window/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "friendly_name": "Ava Chen",
    "type": 1,
    "start_time": "string",
    "duration": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/create-maintenance-window/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "friendly_name": "Ava Chen",
      "type": 1,
      "start_time": "string",
      "duration": 1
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
      "mwindow": {},
      "stat": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Maintenance Window action reference](actions/create-maintenance-window.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uptimeRobot/latest/actions/create-maintenance-window).
