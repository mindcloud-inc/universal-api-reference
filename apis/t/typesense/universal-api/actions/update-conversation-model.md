# Typesense: Update Conversation Model

Updates a conversation model in Typesense.

```
POST https://connect.mindcloud.co/v2/universal/apps/typesense/actions/update-conversation-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typesense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typesense/actions/update-conversation-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": {},
    "modelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typesense/actions/update-conversation-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": {},
      "modelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | object | yes | Conversation model update JSON body. |
| `modelId` | string | yes | Conversation model ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "history_collection": "string",
      "id": "string",
      "model_name": "Ava Chen",
      "response": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `history_collection` | string |  |
| `id` | string |  |
| `model_name` | string |  |
| `response` | object |  |

## Native endpoint

Through the native Typesense API, this operation is `PUT /conversations/models/{{modelId}}` (base URL `https://5brh8vz1lictf0jop-1.a2.typesense.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-conversation-model.md) for the provider-specific parameters and requirements.

