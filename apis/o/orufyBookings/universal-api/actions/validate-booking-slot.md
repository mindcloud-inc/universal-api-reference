# Orufy Bookings: Validate Booking Slot



```
POST https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/validate-booking-slot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orufy Bookings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/validate-booking-slot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessLink": "https://example.com",
    "slug": "string",
    "timezone": "string",
    "time[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/validate-booking-slot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessLink": "https://example.com",
      "slug": "string",
      "timezone": "string",
      "time[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessLink` | string | yes | The Orufy access link, for example `mindcloud`. |
| `slug` | string | yes | The public event slug, for example `30-min-intro-call`. |
| `timezone` | string | yes | An IANA timezone, for example `America/Sao_Paulo`. |
| `time[]` | array<object> | yes | An array of time objects. Each item must include a `time` ISO datetime value. |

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

Through the native Orufy Bookings API, this operation is `POST /meet/slot/validate` (base URL `https://bookings.orufy.com/api/v1/bookings`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-booking-slot.md) for the provider-specific parameters and requirements.

