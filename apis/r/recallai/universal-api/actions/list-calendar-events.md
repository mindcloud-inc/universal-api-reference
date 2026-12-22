# Recallai: List Calendar Events

Retrieves calendar events from Recallai.

```
POST https://connect.mindcloud.co/v2/universal/apps/recallai/actions/list-calendar-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recallai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recallai/actions/list-calendar-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recallai/actions/list-calendar-events/run', {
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
| `calendarId` | string | no | Calendar ID |
| `cursor` | string | no | The pagination cursor value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bots": [
        {}
      ],
      "calendar_id": "string",
      "created_at": "string",
      "end_time": "string",
      "ical_uid": "string",
      "id": "string",
      "is_deleted": true,
      "meeting_platform": {},
      "meeting_url": "https://example.com",
      "platform": "string",
      "platform_id": "string",
      "raw": "string",
      "start_time": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bots` | array<object> |  |
| `calendar_id` | string |  |
| `created_at` | string |  |
| `end_time` | string |  |
| `ical_uid` | string |  |
| `id` | string |  |
| `is_deleted` | boolean |  |
| `meeting_platform` | object |  |
| `meeting_url` | string |  |
| `platform` | string |  |
| `platform_id` | string |  |
| `raw` | string |  |
| `start_time` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Recallai API, this operation is `GET /api/v2/calendar-events/` (base URL `https://{{credentials.workspaceRegion}}.recall.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calendar-events.md) for the provider-specific parameters and requirements.

