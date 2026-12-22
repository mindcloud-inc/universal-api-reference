# HITL Platform: List Loop Requests



```
POST https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/list-loop-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HITL Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/list-loop-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "loopId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/list-loop-requests/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "loopId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `loopId` | string | yes | The loop whose requests should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "loop_id": "string",
      "requests": [
        {
          "api_key_id": "string",
          "assignee_role": "string",
          "broadcasted_at": "2026-05-07T12:00:00.000Z",
          "broadcasted_to": [
            {
              "email": "ava@example.com",
              "notification_error": "string",
              "notification_sent": true,
              "role": "string",
              "user_id": "string"
            }
          ],
          "created_at": "2026-05-07T12:00:00.000Z",
          "creator_id": "string",
          "default_response": "string",
          "id": "string",
          "loop_id": "string",
          "platform": "string",
          "priority": "string",
          "processing_type": "string",
          "request_text": "string",
          "response_type": "string",
          "status": "string",
          "timeout_at": "2026-05-07T12:00:00.000Z",
          "type": "string",
          "updated_at": "2026-05-07T12:00:00.000Z",
          "user_agent": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `loop_id` | string |  |
| `requests[].api_key_id` | string |  |
| `requests[].assignee_role` | string |  |
| `requests[].broadcasted_at` | date |  |
| `requests[].broadcasted_to[].email` | string |  |
| `requests[].broadcasted_to[].notification_error` | string |  |
| `requests[].broadcasted_to[].notification_sent` | boolean |  |
| `requests[].broadcasted_to[].role` | string |  |
| `requests[].broadcasted_to[].user_id` | string |  |
| `requests[].created_at` | date |  |
| `requests[].creator_id` | string |  |
| `requests[].default_response` | string |  |
| `requests[].id` | string |  |
| `requests[].loop_id` | string |  |
| `requests[].platform` | string |  |
| `requests[].priority` | string |  |
| `requests[].processing_type` | string |  |
| `requests[].request_text` | string |  |
| `requests[].response_type` | string |  |
| `requests[].status` | string |  |
| `requests[].timeout_at` | date |  |
| `requests[].type` | string |  |
| `requests[].updated_at` | date |  |
| `requests[].user_agent` | string |  |

## Native endpoint

Through the native HITL Platform API, this operation is `GET /api/loops/:loopId/requests` (base URL `https://api.hitl.sh/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-loop-requests.md) for the provider-specific parameters and requirements.

