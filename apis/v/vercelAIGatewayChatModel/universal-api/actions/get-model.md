# Vercel AI Gateway Chat Model: Get Model

Retrieves a specific model from Vercel AI Gateway.

```
POST https://connect.mindcloud.co/v2/universal/apps/vercelAIGatewayChatModel/actions/get-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vercel AI Gateway Chat Model `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercelAIGatewayChatModel/actions/get-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercelAIGatewayChatModel/actions/get-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `model` | string | yes | Model identifier in creator/model format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contextWindow": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "maxTokens": 1,
      "name": "Ava Chen",
      "ownedBy": "string",
      "releasedAt": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contextWindow` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `id` | string |  |
| `maxTokens` | number |  |
| `name` | string |  |
| `ownedBy` | string |  |
| `releasedAt` | date |  |
| `type` | string |  |

## Native endpoint

Through the native Vercel AI Gateway Chat Model API, this operation is `GET /models/:model` (base URL `https://ai-gateway.vercel.sh/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-model.md) for the provider-specific parameters and requirements.

