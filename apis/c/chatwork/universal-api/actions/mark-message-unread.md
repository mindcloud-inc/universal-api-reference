# Chatwork: Mark Message Unread



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/mark-message-unread/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/mark-message-unread/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "123456789",
    "messageId": "2082913413591470080"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/mark-message-unread/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "123456789",
      "messageId": "2082913413591470080"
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
| `messageId` | string | yes | Message ID to mark as unread. Example: `2082913413591470080`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mentionNum": 1,
      "unreadNum": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mentionNum` | number |  |
| `unreadNum` | number |  |

## Native endpoint

Through the native Chatwork API, this operation is `PUT /rooms/:room_id/messages/unread` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mark-message-unread.md) for the provider-specific parameters and requirements.

