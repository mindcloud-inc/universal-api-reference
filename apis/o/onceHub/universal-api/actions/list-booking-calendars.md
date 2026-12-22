# OnceHub: List Booking Calendars



```
POST https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/list-booking-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnceHub `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/list-booking-calendars/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/list-booking-calendars/run', {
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
      "durationMinutes": 1,
      "host": "string",
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "published": true,
      "subject": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `durationMinutes` | number |  |
| `host` | string |  |
| `id` | string |  |
| `name` | string |  |
| `object` | string |  |
| `published` | boolean |  |
| `subject` | string |  |
| `url` | string |  |

## Native endpoint

Through the native OnceHub API, this operation is `GET /v2/booking-calendars` (base URL `https://api.oncehub.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-booking-calendars.md) for the provider-specific parameters and requirements.

