# GPT Chatbot: Get Session History

Retrieves a session's plain-text chat history from GPT Chatbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/gPTChatbot/actions/get-session-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GPT Chatbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gPTChatbot/actions/get-session-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gPTChatbot/actions/get-session-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionUuid` | string | yes | Session uuid. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "transcript": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `transcript` | string |  |

## Native endpoint

Through the native GPT Chatbot API, this operation is `GET /session/:uuid/messages/plain-text` (base URL `https://app.gptchatbot.it/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session-history.md) for the provider-specific parameters and requirements.

