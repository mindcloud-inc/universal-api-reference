# Orufy Bookings: Get Public Event



```
POST https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-public-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orufy Bookings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-public-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessLink": "https://example.com",
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-public-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessLink": "https://example.com",
      "slug": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentsDetails": [
        {}
      ],
      "description": "string",
      "duration": 1,
      "Id": "string",
      "location": "string",
      "name": "Ava Chen",
      "questions": [
        {}
      ],
      "schedule": {},
      "slug": "string",
      "status": "string",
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
| `description` | string |  |
| `duration` | number |  |
| `Id` | string |  |
| `location` | string |  |
| `name` | string |  |
| `questions` | array<object> |  |
| `schedule` | object |  |
| `slug` | string |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Orufy Bookings API, this operation is `GET /website/event/:accessLink/:slug` (base URL `https://bookings.orufy.com/api/v1/bookings`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-event.md) for the provider-specific parameters and requirements.

