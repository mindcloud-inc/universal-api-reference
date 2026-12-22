# ChatBot: Get User

Retrieves user details from ChatBot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "69bae98566f10f0007c4e5eb"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBot/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "69bae98566f10f0007c4e5eb"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The required ChatBot user ID from the request path. Example: `69bae98566f10f0007c4e5eb`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "banned": true,
      "conversations": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "lastSeen": "2026-05-07T12:00:00.000Z",
      "sessionAttributes": {},
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object |  |
| `banned` | boolean |  |
| `conversations` | array<object> |  |
| `createdAt` | date |  |
| `id` | string |  |
| `lastSeen` | date |  |
| `sessionAttributes` | object |  |
| `userId` | string |  |

## Native endpoint

Through the native ChatBot API, this operation is `GET /users/:id` (base URL `https://api.chatbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

