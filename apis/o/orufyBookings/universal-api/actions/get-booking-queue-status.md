# Orufy Bookings: Get Booking Queue Status



```
POST https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-booking-queue-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orufy Bookings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-booking-queue-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queueId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-booking-queue-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queueId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queueId` | string | yes | The queue identifier returned by Create Booking. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendee": {},
      "isSuccess": true,
      "meet": [
        {}
      ],
      "queueStatus": "string",
      "redirectUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendee` | object |  |
| `isSuccess` | boolean |  |
| `meet` | array<object> |  |
| `queueStatus` | string |  |
| `redirectUrl` | string |  |

## Native endpoint

Through the native Orufy Bookings API, this operation is `GET /meet/queue-event/status/:queueId` (base URL `https://bookings.orufy.com/api/v1/bookings`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-booking-queue-status.md) for the provider-specific parameters and requirements.

