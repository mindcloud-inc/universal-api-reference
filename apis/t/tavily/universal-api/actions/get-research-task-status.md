# Tavily: Get Research Task Status

Retrieves Tavily research task status and results by request ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/tavily/actions/get-research-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tavily `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tavily/actions/get-research-task-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tavily/actions/get-research-task-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | The unique identifier of the research task. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "request_id": "string",
      "response_time": 1,
      "sources": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Research report content returned by Tavily. |
| `created_at` | date | Timestamp when the research task was created. |
| `request_id` | string | Unique request identifier for the research task. |
| `response_time` | number | Time in seconds it took to complete the request. |
| `sources` | array<object> | Sources used in the research report. |
| `status` | string | Current status of the research task. |

## Native endpoint

Through the native Tavily API, this operation is `GET /research/:request_id` (base URL `https://api.tavily.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-research-task-status.md) for the provider-specific parameters and requirements.

