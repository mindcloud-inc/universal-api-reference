# Instructure: Delete Calendar Event

Deletes a calendar event from Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/delete-calendar-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/delete-calendar-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/delete-calendar-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | The Canvas calendar event ID. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allDay": true,
      "contextCode": "string",
      "description": "string",
      "endAt": "string",
      "htmlUrl": "https://example.com",
      "id": 1,
      "locationName": "Ava Chen",
      "startAt": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allDay` | boolean |  |
| `contextCode` | string |  |
| `description` | string |  |
| `endAt` | string |  |
| `htmlUrl` | string |  |
| `id` | number |  |
| `locationName` | string |  |
| `startAt` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Instructure API, this operation is `DELETE /calendar_events/:event_id` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-calendar-event.md) for the provider-specific parameters and requirements.

