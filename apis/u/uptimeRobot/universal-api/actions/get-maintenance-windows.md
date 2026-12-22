# UptimeRobot: Get Maintenance Windows

Retrieves maintenance windows and details from UptimeRobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-maintenance-windows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UptimeRobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-maintenance-windows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-maintenance-windows/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mwindows` | string | no | Optional dash-separated maintenance window IDs to filter. |
| `offset` | number | no | Pagination offset. |
| `limit` | number | no | Pagination limit, max 50. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mwindows": [
        {}
      ],
      "pagination": {},
      "stat": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mwindows` | array<object> |  |
| `pagination` | object |  |
| `stat` | string |  |

## Native endpoint

Through the native UptimeRobot API, this operation is `POST /getMWindows` (base URL `https://api.uptimerobot.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-maintenance-windows.md) for the provider-specific parameters and requirements.

