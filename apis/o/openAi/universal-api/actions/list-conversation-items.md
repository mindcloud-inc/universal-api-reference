# Open AI: List Conversation Items

Retrieves items from a conversation in Open AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/openAi/actions/list-conversation-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openAi/actions/list-conversation-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversation_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openAi/actions/list-conversation-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversation_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversation_id` | string | yes | Conversation ID to list items for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "id": "string",
          "type": "string"
        }
      ],
      "first_id": "string",
      "has_more": true,
      "last_id": "string",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].id` | string | Conversation item ID. |
| `data[].type` | string | Conversation item type. |
| `first_id` | string | First item ID. |
| `has_more` | boolean | Whether more items are available. |
| `last_id` | string | Last item ID. |
| `object` | string | List object type. |

## Native endpoint

Through the native Open AI API, this operation is `GET v1/conversations/:conversation_id/items` (base URL `https://api.openai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-items.md) for the provider-specific parameters and requirements.

