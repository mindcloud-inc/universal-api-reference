# UptimeRobot: Update Monitor

Updates an existing monitor in UptimeRobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/update-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UptimeRobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/update-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/update-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `friendly_name` | string | no | Optional new display name. |
| `id` | number | yes | ID of the monitor to update. |
| `status` | number | no | Optional monitor state. Legacy docs: 0 pause, 1 resume. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "monitor": {},
      "stat": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `monitor` | object |  |
| `stat` | string |  |

## Native endpoint

Through the native UptimeRobot API, this operation is `POST /editMonitor` (base URL `https://api.uptimerobot.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-monitor.md) for the provider-specific parameters and requirements.

