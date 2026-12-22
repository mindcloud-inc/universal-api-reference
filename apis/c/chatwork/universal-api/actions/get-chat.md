# Chatwork: Get Chat



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/get-chat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/get-chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "123456789"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/get-chat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "123456789"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | number | yes | Room ID. Example: `123456789`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "fileNum": 1,
      "iconPath": "string",
      "lastUpdateTime": 1,
      "mentionNum": 1,
      "messageNum": 1,
      "mytaskNum": 1,
      "name": "Ava Chen",
      "role": "string",
      "roomId": 1,
      "sticky": true,
      "taskNum": 1,
      "type": "string",
      "unreadNum": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `fileNum` | number |  |
| `iconPath` | string |  |
| `lastUpdateTime` | number |  |
| `mentionNum` | number |  |
| `messageNum` | number |  |
| `mytaskNum` | number |  |
| `name` | string |  |
| `role` | string |  |
| `roomId` | number |  |
| `sticky` | boolean |  |
| `taskNum` | number |  |
| `type` | string |  |
| `unreadNum` | number |  |

## Native endpoint

Through the native Chatwork API, this operation is `GET /rooms/:room_id` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chat.md) for the provider-specific parameters and requirements.

