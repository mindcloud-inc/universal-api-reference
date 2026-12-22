# Langfuse: Get Trace

Retrieves a trace from Langfuse.

```
POST https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/get-trace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langfuse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/get-trace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "traceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/get-trace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "traceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no |  |
| `traceId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "environment": "string",
      "id": "string",
      "input": "string",
      "metadata": "string",
      "name": "Ava Chen",
      "output": "string",
      "public": true,
      "release": "string",
      "sessionId": "string",
      "tags": [
        "string"
      ],
      "timestamp": "2026-05-07T12:00:00.000Z",
      "userId": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `environment` | string |  |
| `id` | string |  |
| `input` | string |  |
| `metadata` | string |  |
| `name` | string |  |
| `output` | string |  |
| `public` | boolean |  |
| `release` | string |  |
| `sessionId` | string |  |
| `tags` | array<string> |  |
| `timestamp` | date |  |
| `userId` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Langfuse API, this operation is `GET /traces/:traceId` (base URL `https://cloud.langfuse.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trace.md) for the provider-specific parameters and requirements.

