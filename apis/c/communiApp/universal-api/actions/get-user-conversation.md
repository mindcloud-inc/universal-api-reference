# Communi App: Get User Conversation



```
POST https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Communi App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "343753-event-1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "343753-event-1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `343753-event-1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_loadStatus": 1,
      "_rls": 1,
      "conversation": "string",
      "id": "string",
      "isMarkedUnseen": true,
      "lastMessageReceivedSerialId": 1,
      "lastMessageSeenSerialId": 1,
      "mute": 1,
      "user": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_loadStatus` | number |  |
| `_rls` | number |  |
| `conversation` | string |  |
| `id` | string |  |
| `isMarkedUnseen` | boolean |  |
| `lastMessageReceivedSerialId` | number |  |
| `lastMessageSeenSerialId` | number |  |
| `mute` | number |  |
| `user` | number |  |

## Native endpoint

Through the native Communi App API, this operation is `GET /rest/userConversation/:id` (base URL `https://api.communiapp.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-conversation.md) for the provider-specific parameters and requirements.

