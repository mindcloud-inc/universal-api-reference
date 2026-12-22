# Chatling: List AI Models

Retrieves AI models from Chatling.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatling/actions/list-ai-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatling/actions/list-ai-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatbotId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatling/actions/list-ai-models/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatbotId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatbotId` | string | yes | The chatbot ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits": "string",
      "id": 1,
      "name": "Ava Chen",
      "temperature": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | string |  |
| `id` | number |  |
| `name` | string |  |
| `temperature` | object |  |

## Native endpoint

Through the native Chatling API, this operation is `GET /chatbots/:chatbotId/ai/kb/models` (base URL `https://api.chatling.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ai-models.md) for the provider-specific parameters and requirements.

