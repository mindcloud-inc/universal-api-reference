# Famulor AI - Voice Agent: Create Conversation

Creates a new conversation in Famulor.

```
POST https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/create-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Famulor AI - Voice Agent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/create-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/create-conversation/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Created conversation details. |
| `message` | string | Result message. |
| `uuid` | string | Conversation UUID. |

## Native endpoint

Through the native Famulor AI - Voice Agent API, this operation is `POST /conversations` (base URL `https://app.famulor.de/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-conversation.md) for the provider-specific parameters and requirements.

