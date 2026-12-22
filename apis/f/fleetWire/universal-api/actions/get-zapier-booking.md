# FleetWire: Get Zapier Booking

Retrieves a Zapier booking from FleetWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/get-zapier-booking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FleetWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/get-zapier-booking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetWire/actions/get-zapier-booking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookingId` | string | yes | The FleetWire booking identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "booking": {},
      "overlappingBookingIds": [
        "string"
      ],
      "overlappingUnavailableBookingIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `booking` | object | FleetWire Zapier booking payload for the requested booking id. |
| `overlappingBookingIds` | array<string> | Booking IDs that overlap the requested booking when present. |
| `overlappingUnavailableBookingIds` | array<string> | Unavailable overlapping booking IDs when present. |

## Native endpoint

Through the native FleetWire API, this operation is `GET /api/v2/zapier/bookings/:b_id` (base URL `https://api.fleetwire.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-zapier-booking.md) for the provider-specific parameters and requirements.

