# Beds24: List Booking Messages

Retrieves messages for a booking from Beds24.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-booking-messages/run', {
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
      "bookingId": 1,
      "id": 1,
      "message": "string",
      "source": "string",
      "time": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookingId` | number |  |
| `id` | number |  |
| `message` | string |  |
| `source` | string |  |
| `time` | date |  |

## Native endpoint

Through the native Beds24 API, this operation is `GET /bookings/messages` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booking-messages.md) for the provider-specific parameters and requirements.

