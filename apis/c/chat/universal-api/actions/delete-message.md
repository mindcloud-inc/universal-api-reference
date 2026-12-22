# 2Chat: Delete Message

Deletes a WhatsApp message from 2Chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/chat/actions/delete-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Chat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chat/actions/delete-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "session_key": "string",
    "message_uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chat/actions/delete-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "session_key": "string",
      "message_uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `session_key` | string | yes | The WhatsApp session key that owns the message. |
| `message_uuid` | string | yes | The UUID of the message to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "messageUuid": "string",
      "success": true,
      "whatsappMessageId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `messageUuid` | string |  |
| `success` | boolean |  |
| `whatsappMessageId` | string |  |

## Native endpoint

Through the native 2Chat API, this operation is `DELETE /whatsapp/message/:session_key/:message_uuid` (base URL `https://api.p.2chat.io/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-message.md) for the provider-specific parameters and requirements.

