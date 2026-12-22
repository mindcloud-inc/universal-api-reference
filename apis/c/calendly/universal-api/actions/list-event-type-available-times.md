# Calendly: List Event Type Available Times

Retrieves available times for a Calendly event type.

```
POST https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-event-type-available-times/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calendly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-event-type-available-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event_type": "https://api.calendly.com/event_types/8d38b11a-269e-4878-ab4a-12048b63906d",
    "start_time": "2026-03-01T15:00:00Z",
    "end_time": "2026-03-01T16:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-event-type-available-times/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event_type": "https://api.calendly.com/event_types/8d38b11a-269e-4878-ab4a-12048b63906d",
      "start_time": "2026-03-01T15:00:00Z",
      "end_time": "2026-03-01T16:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event_type` | list | yes | Event type URI. One of: `https://api.calendly.com/event_types/8d38b11a-269e-4878-ab4a-12048b63906d`. Default: `https://api.calendly.com/event_types/8d38b11a-269e-4878-ab4a-12048b63906d`. |
| `start_time` | date | yes | Start of interval (ISO-8601). Default: `2026-03-01T15:00:00Z`. |
| `end_time` | date | yes | End of interval (ISO-8601). Default: `2026-03-01T16:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collection": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collection` | array<object> | Available time slot records for the event type. |

## Native endpoint

Through the native Calendly API, this operation is `GET /event_type_available_times` (base URL `https://api.calendly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-type-available-times.md) for the provider-specific parameters and requirements.

