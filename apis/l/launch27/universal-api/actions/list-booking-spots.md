# Launch27: List Booking Spots

Retrieves available booking spots from Launch27.

```
POST https://connect.mindcloud.co/v2/universal/apps/launch27/actions/list-booking-spots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch27 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launch27/actions/list-booking-spots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "location_id": 1,
    "duration": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launch27/actions/list-booking-spots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
      "location_id": 1,
      "duration": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Start date for booking spot availability in YYYY-MM-DD format. |
| `location_id` | number | yes | Launch27 location ID to search for available spots. |
| `duration` | number | yes | Requested service duration in minutes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "end_time": "string",
      "holiday": true,
      "spots": [
        {}
      ],
      "start_time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `end_time` | string |  |
| `holiday` | boolean |  |
| `spots` | array<object> |  |
| `start_time` | string |  |

## Native endpoint

Through the native Launch27 API, this operation is `POST booking/spots` (base URL `https://{{credentials.subdomain}}.launch27.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booking-spots.md) for the provider-specific parameters and requirements.

