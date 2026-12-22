# Novacal: Book Event

Creates a new event booking in Novacal.

```
POST https://connect.mindcloud.co/v2/universal/apps/novacal/actions/book-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novacal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novacal/actions/book-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novacal/actions/book-event/run', {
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
      "end": "2026-05-07T12:00:00.000Z",
      "event_type_id": 1,
      "form_field_answers": {},
      "id": "string",
      "location": {},
      "name": "Ava Chen",
      "start": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | date | Event end time. |
| `event_type_id` | number | Associated event type ID. |
| `form_field_answers` | object | Booking form answers. |
| `id` | string | Event ID. |
| `location` | object | Event location details. |
| `name` | string | Event name. |
| `start` | date | Event start time. |
| `status` | string | Event status. |

## Native endpoint

Through the native Novacal API, this operation is `POST /v1/events` (base URL `https://api.novacal.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/book-event.md) for the provider-specific parameters and requirements.

