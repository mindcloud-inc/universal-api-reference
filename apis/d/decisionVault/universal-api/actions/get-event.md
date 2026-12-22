# DecisionVault: Get Event

Retrieves an event from DecisionVault by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DecisionVault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-event/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-event/run', {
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
| `eventId` | string | yes | The event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event_id": "string",
      "event_type": "string",
      "matter": {},
      "meta": {},
      "occured_at": "2026-05-07T12:00:00.000Z",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event_id` | string |  |
| `event_type` | string |  |
| `matter` | object |  |
| `meta` | object |  |
| `occured_at` | date |  |
| `user` | object |  |

## Native endpoint

Through the native DecisionVault API, this operation is `GET /events/:event_id` (base URL `https://api.decisionvault.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

