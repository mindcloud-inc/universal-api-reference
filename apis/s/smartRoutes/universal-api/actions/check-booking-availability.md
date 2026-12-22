# SmartRoutes: Check Booking Availability



```
POST https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/check-booking-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartRoutes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/check-booking-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "order.type": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/check-booking-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
      "order.type": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Requested date for booking availability in YYYY-MM-DD format. |
| `order.type` | string | yes | Whether to check delivery or pickup availability. One of: `0`, `1`. |
| `order.deliveryLat` | number | no | Delivery latitude for availability checks. |
| `order.deliveryLng` | number | no | Delivery longitude for availability checks. |
| `order.deliveryDuration` | number | no | Delivery duration in minutes. |
| `order.pickupLat` | number | no | Pickup latitude for availability checks. |
| `order.pickupLng` | number | no | Pickup longitude for availability checks. |
| `order.pickupDuration` | number | no | Pickup duration in minutes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean | Whether the booking request is currently available. |

## Native endpoint

Through the native SmartRoutes API, this operation is `POST /booking/availability` (base URL `https://api.smartroutes.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-booking-availability.md) for the provider-specific parameters and requirements.

