# Chatwork: List Chat Members



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/list-chat-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/list-chat-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/list-chat-members/run', {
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
      "accountId": 1,
      "avatarImageUrl": "https://example.com",
      "chatworkId": "string",
      "department": "string",
      "name": "Ava Chen",
      "organizationId": 1,
      "organizationName": "Ava Chen",
      "role": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `avatarImageUrl` | string |  |
| `chatworkId` | string |  |
| `department` | string |  |
| `name` | string |  |
| `organizationId` | number |  |
| `organizationName` | string |  |
| `role` | string |  |

## Native endpoint

Through the native Chatwork API, this operation is `GET /rooms/:room_id/members` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chat-members.md) for the provider-specific parameters and requirements.

