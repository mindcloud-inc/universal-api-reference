# Better Stack Telemetry Universal API Examples

These examples use the MindCloud API key and Better Stack Telemetry connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Export Dashboard

Exports a dashboard from Better Stack Telemetry.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/export-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "164807"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/export-dashboard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "164807"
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

See the full [Export Dashboard action reference](actions/export-dashboard.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/betterStackTelemetry/latest/actions/export-dashboard).

## Create Exploration Alert

Creates a new exploration alert in Better Stack Telemetry.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/create-exploration-alert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "explorationId": "746510",
    "name": "mc-stage3-alert-paused",
    "alertType": "threshold",
    "confirmationPeriod": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/create-exploration-alert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "explorationId": "746510",
      "name": "mc-stage3-alert-paused",
      "alertType": "threshold",
      "confirmationPeriod": "0"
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

See the full [Create Exploration Alert action reference](actions/create-exploration-alert.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/betterStackTelemetry/latest/actions/create-exploration-alert).
