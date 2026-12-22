# Routee: Start playing a text-to-speech message to an active call

Starts playing a text-to-speech message to an active call in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/start-playing-a-text-to-speech-message-to-an-active-call/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/start-playing-a-text-to-speech-message-to-an-active-call/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/start-playing-a-text-to-speech-message-to-an-active-call/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "string",
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | The id of the voice call |
| `text` | string | yes | The text of the voice message to be played |
| `gender` | string | no | The gender of the voice message to be played. Check [here](/docs/text-to-speech) for possible values |
| `language` | string | no | The language of the voice message to be played. Check [here](/docs/text-to-speech) for possible values |
| `multiplex` | boolean | no | When set to true, the original audio is mixed together with the text-to-speech message. Default value false |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "message": "string",
      "messageId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `message` | string |  |
| `messageId` | string |  |

## Native endpoint

Through the native Routee API, this operation is `POST /voice/conversation/:messageId/talk` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-playing-a-text-to-speech-message-to-an-active-call.md) for the provider-specific parameters and requirements.

