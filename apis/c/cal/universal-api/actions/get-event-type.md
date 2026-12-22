# Cal.com: Get Event Type

Retrieves an event type from Cal.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/cal/actions/get-event-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cal.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cal/actions/get-event-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventTypeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cal/actions/get-event-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventTypeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventTypeId` | list | yes | Event type identifier from Cal.com path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookingUrl": "https://example.com",
      "currency": "string",
      "description": "string",
      "hidden": true,
      "id": 1,
      "lengthInMinutes": 1,
      "locations": [
        {}
      ],
      "metadata": {},
      "scheduleId": 1,
      "slug": "string",
      "title": "string",
      "users": [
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
| `bookingUrl` | string |  |
| `currency` | string |  |
| `description` | string |  |
| `hidden` | boolean |  |
| `id` | number |  |
| `lengthInMinutes` | number |  |
| `locations` | array<object> |  |
| `metadata` | object |  |
| `scheduleId` | number |  |
| `slug` | string |  |
| `title` | string |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Cal.com API, this operation is `GET /event-types/:eventTypeId` (base URL `https://api.cal.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-type.md) for the provider-specific parameters and requirements.

