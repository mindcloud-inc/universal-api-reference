# Fluents: End Call

Ends an active call in Fluents.

```
POST https://connect.mindcloud.co/v2/universal/apps/fluents/actions/end-call/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fluents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluents/actions/end-call/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluents/actions/end-call/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Fluents call ID to end. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agent": {},
      "end_time": "string",
      "errors": [
        "string"
      ],
      "from_number": "string",
      "id": "string",
      "is_outgoing": true,
      "recording_available": true,
      "start_time": "string",
      "status": "string",
      "to_number": "string",
      "transcript": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agent` | object |  |
| `end_time` | string |  |
| `errors` | array<string> |  |
| `from_number` | string |  |
| `id` | string |  |
| `is_outgoing` | boolean |  |
| `recording_available` | boolean |  |
| `start_time` | string |  |
| `status` | string |  |
| `to_number` | string |  |
| `transcript` | string |  |
| `user_id` | string |  |

## Native endpoint

Through the native Fluents API, this operation is `POST /calls/end` (base URL `https://api.fluents.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/end-call.md) for the provider-specific parameters and requirements.

