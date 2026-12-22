# Orufy Bookings: List Public Events



```
POST https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/list-public-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orufy Bookings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/list-public-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessLink": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/list-public-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessLink": "https://example.com"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentsDetails": [
        {}
      ],
      "availableDuration": [
        {}
      ],
      "description": "string",
      "duration": 1,
      "location": "string",
      "modes": [
        {}
      ],
      "name": "Ava Chen",
      "slug": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentsDetails` | array<object> |  |
| `availableDuration` | array<object> |  |
| `description` | string |  |
| `duration` | number |  |
| `location` | string |  |
| `modes` | array<object> |  |
| `name` | string |  |
| `slug` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Orufy Bookings API, this operation is `GET /website/events/:accessLink` (base URL `https://bookings.orufy.com/api/v1/bookings`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-public-events.md) for the provider-specific parameters and requirements.

