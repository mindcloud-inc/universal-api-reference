# Chatwork: Leave or Delete Chat



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/leave-or-delete-chat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/leave-or-delete-chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "12345",
    "actionType": "delete"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/leave-or-delete-chat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "12345",
      "actionType": "delete"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | number | yes | Room ID Example: `12345`. |
| `actionType` | list<string> | yes | Whether to leave or delete the room One of: `delete`, `leave`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "roomId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `roomId` | number |  |

## Native endpoint

Through the native Chatwork API, this operation is `DELETE /rooms/:room_id` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/leave-or-delete-chat.md) for the provider-specific parameters and requirements.

