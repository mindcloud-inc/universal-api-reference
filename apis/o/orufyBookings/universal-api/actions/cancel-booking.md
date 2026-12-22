# Orufy Bookings: Cancel Booking



```
POST https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/cancel-booking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orufy Bookings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/cancel-booking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "attendeeId": "string",
    "meetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/cancel-booking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "attendeeId": "string",
      "meetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attendeeId` | string | yes | The attendee identifier returned by Get Booking Queue Status or Reschedule Booking. |
| `meetId` | string | yes | The meet identifier returned by Get Booking Queue Status or Reschedule Booking. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isSuccess": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isSuccess` | boolean |  |

## Native endpoint

Through the native Orufy Bookings API, this operation is `PATCH /meet/cancel` (base URL `https://bookings.orufy.com/api/v1/bookings`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-booking.md) for the provider-specific parameters and requirements.

