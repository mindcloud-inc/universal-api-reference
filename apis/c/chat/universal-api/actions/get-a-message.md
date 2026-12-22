# 2Chat: Get a Message

Retrieves a WhatsApp message from 2Chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/chat/actions/get-a-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Chat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chat/actions/get-a-message/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chat/actions/get-a-message/run', {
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
| `message_uuid` | string | yes | The UUID of the message to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "isFromAgent": true,
        "isFromApi": true,
        "isFromChatter": true,
        "isFromFlowRun": true,
        "message": {
          "text": "string"
        },
        "processed": true,
        "sentBy": "string",
        "sessionKey": "string",
        "uuid": "string",
        "waMsgAck": {},
        "waMsgId": {}
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message.createdAt` | date |  |
| `message.id` | string |  |
| `message.isFromAgent` | boolean |  |
| `message.isFromApi` | boolean |  |
| `message.isFromChatter` | boolean |  |
| `message.isFromFlowRun` | boolean |  |
| `message.message.text` | string |  |
| `message.processed` | boolean |  |
| `message.sentBy` | string |  |
| `message.sessionKey` | string |  |
| `message.uuid` | string |  |
| `message.waMsgAck` | object |  |
| `message.waMsgId` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native 2Chat API, this operation is `GET /whatsapp/message/:session_key/:message_uuid` (base URL `https://api.p.2chat.io/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-message.md) for the provider-specific parameters and requirements.

