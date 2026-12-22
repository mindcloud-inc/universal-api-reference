# WotNot: Send Agent Voice Response

Creates an agent voice message in WotNot.

```
POST https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/send-agent-voice-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WotNot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/send-agent-voice-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "string",
    "message.file.path": "string",
    "message.file.size": 1,
    "message.file.type": "string",
    "message.file.name": "Ava Chen",
    "user.by": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/send-agent-voice-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "string",
      "message.file.path": "string",
      "message.file.size": 1,
      "message.file.type": "string",
      "message.file.name": "Ava Chen",
      "user.by": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes | Conversation ID |
| `message.file.path` | string | yes | Public voice file URL |
| `message.file.size` | number | yes | Voice file size in MB |
| `message.file.type` | string | yes | Voice file MIME type |
| `message.file.name` | string | yes | Voice filename |
| `user.by` | string | yes | Agent email sending the response |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native WotNot API returns.

## Native endpoint

Through the native WotNot API, this operation is `POST /api/v1/conversation/:conversation_id/messages` (base URL `https://api.wotnot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-agent-voice-response.md) for the provider-specific parameters and requirements.

