# Chatwork: List Chat Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/list-chat-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/list-chat-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/list-chat-tasks/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | no | Account ID. Example: `12345`. |
| `assignedByAccountId` | number | no | Account ID of the user who assigned the task. Example: `12345`. |
| `status` | list<string> | no | Completion status of the task. One of: `done`, `open`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {
        "accountId": 1,
        "avatarImageUrl": "https://example.com",
        "name": "Ava Chen"
      },
      "assignedByAccount": {
        "accountId": 1,
        "avatarImageUrl": "https://example.com",
        "name": "Ava Chen"
      },
      "body": "string",
      "limitTime": 1,
      "limitType": "string",
      "messageId": "string",
      "status": "string",
      "taskId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account.accountId` | number |  |
| `account.avatarImageUrl` | string |  |
| `account.name` | string |  |
| `assignedByAccount.accountId` | number |  |
| `assignedByAccount.avatarImageUrl` | string |  |
| `assignedByAccount.name` | string |  |
| `body` | string |  |
| `limitTime` | number |  |
| `limitType` | string |  |
| `messageId` | string |  |
| `status` | string |  |
| `taskId` | number |  |

## Native endpoint

Through the native Chatwork API, this operation is `GET /rooms/:room_id/tasks` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chat-tasks.md) for the provider-specific parameters and requirements.

