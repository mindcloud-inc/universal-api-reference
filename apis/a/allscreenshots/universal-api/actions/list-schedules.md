# Allscreenshots: List Schedules

Retrieves recurring screenshot schedules from Allscreenshots.

```
POST https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/list-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Allscreenshots `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/list-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/list-schedules/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "lastRunAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "nextRunAt": "2026-05-07T12:00:00.000Z",
      "schedule": "string",
      "scheduleId": "string",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lastRunAt` | date |  |
| `name` | string |  |
| `nextRunAt` | date |  |
| `schedule` | string |  |
| `scheduleId` | string |  |
| `status` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Allscreenshots API, this operation is `GET /v1/schedules` (base URL `https://api.allscreenshots.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-schedules.md) for the provider-specific parameters and requirements.

