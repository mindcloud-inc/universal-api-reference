# Vercel AI Gateway Chat Model: Get Model Endpoints

Retrieves provider endpoints for a specific Vercel AI Gateway model.

```
POST https://connect.mindcloud.co/v2/universal/apps/vercelAIGatewayChatModel/actions/get-model-endpoints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vercel AI Gateway Chat Model `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercelAIGatewayChatModel/actions/get-model-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "creator": "string",
    "model": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercelAIGatewayChatModel/actions/get-model-endpoints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "creator": "string",
      "model": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `creator` | string | yes | Model creator slug, such as google or openai. |
| `model` | string | yes | Model slug without the creator prefix. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "architecture": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "endpoints": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "releasedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `architecture` | object | Architecture metadata including modalities. |
| `createdAt` | date | Model creation timestamp. |
| `description` | string | Provider description of the model. |
| `endpoints` | array<object> | Available provider endpoints for this model. |
| `id` | string | Fully qualified model identifier. |
| `name` | string | Human-readable model name. |
| `releasedAt` | date | Model release timestamp. |

## Native endpoint

Through the native Vercel AI Gateway Chat Model API, this operation is `GET /models/:creator/:model/endpoints` (base URL `https://ai-gateway.vercel.sh/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-model-endpoints.md) for the provider-specific parameters and requirements.

