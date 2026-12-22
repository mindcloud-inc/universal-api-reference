# Vybit: List Logs for Subscription Following



```
POST https://connect.mindcloud.co/v2/universal/apps/vybit/actions/list-logs-for-subscription-following/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vybit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/list-logs-for-subscription-following/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "followingKey": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vybit/actions/list-logs-for-subscription-following/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "followingKey": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `followingKey` | string | yes | The unique following key of the subscription whose logs to list. |
| `limit` | number | no | Maximum number of log records to return. |
| `offset` | number | no | Number of log records to skip. |
| `search` | string | no | Search logs by vybit name or diagnostic fields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "imageUrl": "https://example.com",
      "key": "string",
      "linkUrl": "https://example.com",
      "log": "string",
      "notification": "string",
      "ownerName": "Ava Chen",
      "senderName": "Ava Chen",
      "soundKey": "string",
      "vybDescription": "string",
      "vybfollowKey": "string",
      "vybKey": "string",
      "vybName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the log entry was created. |
| `imageUrl` | string | Image URL included with the notification, when present. |
| `key` | string | Unique log entry identifier. |
| `linkUrl` | string | Link URL included with the notification, when present. |
| `log` | string | Custom log text attached to the notification. |
| `notification` | string | Notification text shown to the recipient. |
| `ownerName` | string | Name of the user who owns or received the notification. |
| `senderName` | string | Name of the user who sent the notification. |
| `soundKey` | string | Key of the sound that was played. |
| `vybDescription` | string | Description of the vybit. |
| `vybfollowKey` | string | Following key when the log was generated from a subscription. |
| `vybKey` | string | Key of the vybit that produced the log, when available. |
| `vybName` | string | Name of the vybit. |

## Native endpoint

Through the native Vybit API, this operation is `GET /logs/subscription/following/{{followingKey}}` (base URL `https://api.vybit.net/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-logs-for-subscription-following.md) for the provider-specific parameters and requirements.

