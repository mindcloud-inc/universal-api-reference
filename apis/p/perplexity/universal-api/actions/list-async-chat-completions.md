# Perplexity: List Async Chat Completions

Retrieves async chat completions from Perplexity.

```
POST https://connect.mindcloud.co/v2/universal/apps/perplexity/actions/list-async-chat-completions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Perplexity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perplexity/actions/list-async-chat-completions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/perplexity/actions/list-async-chat-completions/run', {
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
      "next_token": "string",
      "requests": [
        {
          "completed_at": 1,
          "created_at": 1,
          "failed_at": 1,
          "id": "string",
          "model": "string",
          "started_at": 1,
          "status": "string"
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
| `next_token` | string |  |
| `requests[].completed_at` | number |  |
| `requests[].created_at` | number |  |
| `requests[].failed_at` | number |  |
| `requests[].id` | string |  |
| `requests[].model` | string |  |
| `requests[].started_at` | number |  |
| `requests[].status` | string |  |

## Native endpoint

Through the native Perplexity API, this operation is `GET /v1/async/sonar` (base URL `https://api.perplexity.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-async-chat-completions.md) for the provider-specific parameters and requirements.

