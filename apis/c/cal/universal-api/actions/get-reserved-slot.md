# Cal.com: Get Reserved Slot

Retrieves a reserved slot from Cal.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/cal/actions/get-reserved-slot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cal.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cal/actions/get-reserved-slot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cal/actions/get-reserved-slot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | Reservation UID from Cal.com path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "eventTypeId": 1,
      "reservationDuration": 1,
      "reservationUid": "string",
      "reservationUntil": "string",
      "slotDuration": 1,
      "slotEnd": "string",
      "slotStart": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `eventTypeId` | number |  |
| `reservationDuration` | number |  |
| `reservationUid` | string |  |
| `reservationUntil` | string |  |
| `slotDuration` | number |  |
| `slotEnd` | string |  |
| `slotStart` | string |  |

## Native endpoint

Through the native Cal.com API, this operation is `GET /slots/reservations/:uid` (base URL `https://api.cal.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reserved-slot.md) for the provider-specific parameters and requirements.

