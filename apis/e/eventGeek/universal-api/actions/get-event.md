# EventGeek: Get Event

Retrieves an event from EventGeek by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventGeek/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EventGeek `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventGeek/actions/get-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event_id": "RXZlbnQtNzg5NDE"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventGeek/actions/get-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event_id": "RXZlbnQtNzg5NDE"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event_id` | string | yes | Circa event identifier. Default: `RXZlbnQtNzg5NDE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "custom_fields": {},
      "end_date": "string",
      "id": "string",
      "location": "string",
      "name": "Ava Chen",
      "roles": [
        "string"
      ],
      "start_date": "string",
      "status": "string",
      "team_id": "string",
      "types": [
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
| `custom_fields` | object |  |
| `end_date` | string |  |
| `id` | string |  |
| `location` | string |  |
| `name` | string |  |
| `roles` | array<string> |  |
| `start_date` | string |  |
| `status` | string |  |
| `team_id` | string |  |
| `types` | array<string> |  |

## Native endpoint

Through the native EventGeek API, this operation is `GET /events/:event_id` (base URL `https://app.circa.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

