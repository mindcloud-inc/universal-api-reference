# PromptLayer Run Agent: Get Request

Retrieves a request from PromptLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PromptLayer Run Agent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/promptLayerRunAgent/actions/get-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | number | yes | PromptLayer request ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "inputTokens": 1,
      "latencyMs": 1,
      "model": "string",
      "outputTokens": 1,
      "price": 1,
      "promptBlueprint": {},
      "provider": "string",
      "requestEndTime": "string",
      "requestId": 1,
      "requestStartTime": "string",
      "success": true,
      "tokens": 1,
      "traceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inputTokens` | number |  |
| `latencyMs` | number |  |
| `model` | string |  |
| `outputTokens` | number |  |
| `price` | number |  |
| `promptBlueprint` | object |  |
| `provider` | string |  |
| `requestEndTime` | string |  |
| `requestId` | number |  |
| `requestStartTime` | string |  |
| `success` | boolean |  |
| `tokens` | number |  |
| `traceId` | string |  |

## Native endpoint

Through the native PromptLayer Run Agent API, this operation is `GET /api/public/v2/requests/:request_id` (base URL `https://api.promptlayer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-request.md) for the provider-specific parameters and requirements.

