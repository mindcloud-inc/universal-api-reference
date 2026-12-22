# Sunshine Conversations: Delete Conversation

Deletes a conversation, its messages, and attachments from Sunshine Conversations.

```
POST https://connect.mindcloud.co/v2/universal/apps/sunshineConversations/actions/delete-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sunshine Conversations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sunshineConversations/actions/delete-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sunshineConversations/actions/delete-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | no | Sunshine Conversations app id. |
| `conversationId` | string | no | Conversation id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversation": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversation` | object | Deleted conversation result. |
| `status` | string | Deletion status. |

## Native endpoint

Through the native Sunshine Conversations API, this operation is `DELETE /apps/:appId/conversations/:conversationId` (base URL `https://api.smooch.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-conversation.md) for the provider-specific parameters and requirements.

