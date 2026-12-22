# Open AI: Get Conversation Item

Retrieves an item from a conversation in Open AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/openAi/actions/get-conversation-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openAi/actions/get-conversation-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversation_id": "string",
    "item_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openAi/actions/get-conversation-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversation_id": "string",
      "item_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversation_id` | string | yes | Conversation ID that owns the item. |
| `item_id` | string | yes | Conversation item ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {
          "text": "string",
          "type": "string"
        }
      ],
      "id": "string",
      "role": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content[].text` | string | Input text. |
| `content[].type` | string | Content type. |
| `id` | string | Conversation item ID. |
| `role` | string | Role for message items. |
| `status` | string | Item status. |
| `type` | string | Conversation item type. |

## Native endpoint

Through the native Open AI API, this operation is `GET v1/conversations/:conversation_id/items/:item_id` (base URL `https://api.openai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation-item.md) for the provider-specific parameters and requirements.

