# ChatPDF: Send Chat Message With References



```
POST https://connect.mindcloud.co/v2/universal/apps/chatPDF/actions/send-chat-message-with-references/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatPDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatPDF/actions/send-chat-message-with-references/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceId": "src_xxxxxx",
    "messages[]": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatPDF/actions/send-chat-message-with-references/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceId": "src_xxxxxx",
      "messages[]": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sourceId` | string | yes | ChatPDF source ID to query. Example: `src_xxxxxx`. |
| `messages[]` | array<object> | yes | Conversation history array of { role, content } objects. Include all relevant prior messages for follow-up questions. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "references": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | ChatPDF answer text with inline page markers. |
| `references` | array<object> | Reference page objects returned by ChatPDF when referenceSources is true. |

## Native endpoint

Through the native ChatPDF API, this operation is `POST /chats/message` (base URL `https://api.chatpdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-chat-message-with-references.md) for the provider-specific parameters and requirements.

