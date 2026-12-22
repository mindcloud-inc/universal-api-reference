# OTO: List Available Time Slots

Retrieves available time slots from the OTO API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oTO/actions/list-available-time-slots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OTO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oTO/actions/list-available-time-slots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serviceType": "string",
    "packageSize": "string",
    "lat": "string",
    "lon": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oTO/actions/list-available-time-slots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serviceType": "string",
      "packageSize": "string",
      "lat": "string",
      "lon": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serviceType` | string | yes | Service type to price or schedule, for example bullet. |
| `packageSize` | string | yes | Package size token used by OTO, for example simCard. |
| `lat` | string | yes | Pickup latitude. |
| `lon` | string | yes | Pickup longitude. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableSlots": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableSlots` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native OTO API, this operation is `POST /availableTimeslots` (base URL `https://api.tryoto.com/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-time-slots.md) for the provider-specific parameters and requirements.

