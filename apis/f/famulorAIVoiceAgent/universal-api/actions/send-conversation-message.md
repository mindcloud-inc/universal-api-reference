# Famulor AI - Voice Agent: Send Conversation Message

Sends a message to a Famulor conversation and returns the reply.

```
POST https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/send-conversation-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Famulor AI - Voice Agent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/send-conversation-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "message": "string",
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/send-conversation-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "message": "string",
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | string | yes | Message text to send into the conversation. |
| `uuid` | string | yes | Conversation UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string",
      "reply": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Created message details. |
| `message` | string | Result message. |
| `reply` | string | Assistant reply text. |

## Native endpoint

Through the native Famulor AI - Voice Agent API, this operation is `POST /conversations/:uuid/messages` (base URL `https://app.famulor.de/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-conversation-message.md) for the provider-specific parameters and requirements.

