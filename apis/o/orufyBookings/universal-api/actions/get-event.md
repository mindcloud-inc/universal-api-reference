# Orufy Bookings: Get Event



```
POST https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orufy Bookings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | The Orufy event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appInfo": {},
      "event": {},
      "isSuccess": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appInfo` | object | Orufy app metadata returned with the event. |
| `event` | object | The requested Orufy event. |
| `isSuccess` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native Orufy Bookings API, this operation is `GET /api/event/:eventId` (base URL `https://bookings.orufy.com/api/v1/bookings`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

