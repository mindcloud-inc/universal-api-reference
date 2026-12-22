# SMS Connexion: Get Conversation Read Status



```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-conversation-read-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-conversation-read-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "9d50be59-158d-4a6d-ae4a-8ca6ba63f69e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-conversation-read-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "9d50be59-158d-4a6d-ae4a-8ca6ba63f69e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes | Conversation UUID. Example: `9d50be59-158d-4a6d-ae4a-8ca6ba63f69e`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "info": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `info` | object |  |

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /conversations/:conversationId/read` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation-read-status.md) for the provider-specific parameters and requirements.

