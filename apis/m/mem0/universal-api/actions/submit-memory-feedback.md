# Mem0: Submit Memory Feedback

Submits feedback for a memory in Mem0.

```
POST https://connect.mindcloud.co/v2/universal/apps/mem0/actions/submit-memory-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mem0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mem0/actions/submit-memory-feedback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mem0/actions/submit-memory-feedback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "feedback": "string",
      "feedback_reason": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `feedback` | string |  |
| `feedback_reason` | string |  |
| `id` | string |  |

## Native endpoint

Through the native Mem0 API, this operation is `POST /v1/feedback/` (base URL `https://api.mem0.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-memory-feedback.md) for the provider-specific parameters and requirements.

