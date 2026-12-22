# Claid AI: Get AI Fashion Models Generation Result

Retrieves an AI fashion model result from Claid AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/get-ai-fashion-models-generation-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Claid AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/get-ai-fashion-models-generation-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "processingRequestId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/get-ai-fashion-models-generation-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "processingRequestId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `processingRequestId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "errors": [
        {}
      ],
      "id": 1,
      "request": {},
      "result": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Request creation timestamp. |
| `errors` | array<object> | Processing errors, if any. |
| `id` | number | Task identifier. |
| `request` | object | Echoed request payload. |
| `result` | object | Input and output image details. |
| `status` | string | Current processing status. |

## Native endpoint

Through the native Claid AI API, this operation is `GET image/ai-fashion-models/:processing_request_id` (base URL `https://api.claid.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ai-fashion-models-generation-result.md) for the provider-specific parameters and requirements.

