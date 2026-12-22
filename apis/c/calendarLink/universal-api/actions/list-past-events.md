# CalendarLink: List Past Events

Retrieves past events from a CalendarLink organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/calendarLink/actions/list-past-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CalendarLink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendarLink/actions/list-past-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organization": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calendarLink/actions/list-past-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organization": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organization` | string | yes | CalendarLink organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "end": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isRecurring": true,
      "location": "string",
      "locationUrl": "https://example.com",
      "rsvp": {},
      "start": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "timezone": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `end` | date |  |
| `id` | string |  |
| `isRecurring` | boolean |  |
| `location` | string |  |
| `locationUrl` | string |  |
| `rsvp` | object |  |
| `start` | date |  |
| `state` | string |  |
| `timezone` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native CalendarLink API, this operation is `GET /:organisation/event/past` (base URL `https://my.calendarlink.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-past-events.md) for the provider-specific parameters and requirements.

