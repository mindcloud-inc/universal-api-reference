# TimelinesAI: Get Message

Retrieves details for a TimelinesAI message.

```
POST https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/get-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimelinesAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/get-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timelinesAI/actions/get-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageUid` | string | yes | UID of the message in the TimelinesAI workspace. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "attachmentUrl": "https://example.com",
        "chatId": 1,
        "fromMe": true,
        "recipientName": "Ava Chen",
        "recipientPhone": "string",
        "senderName": "Ava Chen",
        "senderPhone": "string",
        "text": "string",
        "timestamp": "string",
        "uid": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.attachmentUrl` | string |  |
| `data.chatId` | number |  |
| `data.fromMe` | boolean |  |
| `data.recipientName` | string |  |
| `data.recipientPhone` | string |  |
| `data.senderName` | string |  |
| `data.senderPhone` | string |  |
| `data.text` | string |  |
| `data.timestamp` | string |  |
| `data.uid` | string |  |
| `status` | string |  |

## Native endpoint

Through the native TimelinesAI API, this operation is `GET /messages/{message_uid}` (base URL `https://app.timelines.ai/integrations/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message.md) for the provider-specific parameters and requirements.

