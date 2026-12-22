# WhautoChat: Send Messenger Media Message

Sends a Messenger media message from WhautoChat.

```
POST https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/send-messenger-media-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhautoChat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/send-messenger-media-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whautoChat/actions/send-messenger-media-message/run', {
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
| `contact.id` | string | no |  |
| `workspace.id` | string | no |  |
| `mediaUrl` | string | no |  |
| `mimeType` | string | no |  |
| `scheduleDateTime` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string |  |
| `id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native WhautoChat API, this operation is `POST /v1/messages/messenger/sendmedia` (base URL `https://api.whauto.chat`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-messenger-media-message.md) for the provider-specific parameters and requirements.

