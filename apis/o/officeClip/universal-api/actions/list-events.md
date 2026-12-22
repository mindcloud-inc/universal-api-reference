# OfficeClip: List Events

Retrieves events from OfficeClip.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeClip `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "endDateTime": "2026-05-07T12:00:00.000Z",
      "eventName": "Ava Chen",
      "eventType": {
        "id": "string",
        "name": "Ava Chen"
      },
      "id": "string",
      "isAllDayEvent": true,
      "security": {
        "append": true,
        "delete": true,
        "read": true,
        "write": true
      },
      "startDateTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endDateTime` | date |  |
| `eventName` | string |  |
| `eventType.id` | string |  |
| `eventType.name` | string |  |
| `id` | string |  |
| `isAllDayEvent` | boolean |  |
| `security.append` | boolean |  |
| `security.delete` | boolean |  |
| `security.read` | boolean |  |
| `security.write` | boolean |  |
| `startDateTime` | date |  |

## Native endpoint

Through the native OfficeClip API, this operation is `GET /api/event-summary` (base URL `https://app.officeclip.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

