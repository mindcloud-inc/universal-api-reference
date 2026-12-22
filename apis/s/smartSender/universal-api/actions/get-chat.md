# Smart Sender: Get Chat

Retrieves a chat from Smart Sender.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-chat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smart Sender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-chat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | string | yes | The Smart Sender chat ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canReply": true,
      "id": 1,
      "image": "string",
      "isClosed": true,
      "lastMessage": {},
      "phone": "string",
      "state": {},
      "timeAnswer": "2026-05-07T12:00:00.000Z",
      "timeClose": "2026-05-07T12:00:00.000Z",
      "title": "string",
      "type": "string",
      "unreadMessages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canReply` | boolean |  |
| `id` | number |  |
| `image` | string |  |
| `isClosed` | boolean |  |
| `lastMessage` | object |  |
| `phone` | string |  |
| `state` | object |  |
| `timeAnswer` | date |  |
| `timeClose` | date |  |
| `title` | string |  |
| `type` | string |  |
| `unreadMessages` | number |  |

## Native endpoint

Through the native Smart Sender API, this operation is `GET /v1/chats/:chatId` (base URL `https://api.smartsender.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chat.md) for the provider-specific parameters and requirements.

