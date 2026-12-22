# Heymarket SMS: List Conversations



```
POST https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/list-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Heymarket SMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/list-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "filters": {},
    "filters.inboxes[]": [
      1
    ]
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/list-conversations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "filters": {},
      "filters.inboxes[]": [1]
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
| `id` | number | yes | User ID used to validate inbox access. |
| `filters` | object | yes | Conversation filters. |
| `filters.inboxes[]` | array<number> | yes | Inbox IDs to include. |
| `filters.closed` | boolean | no | Filter by closed conversations. |
| `filters.unread` | boolean | no | Filter by unread conversations for the given user. |
| `date` | date | no | Last updated timestamp for pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigned": 1,
      "blocked": true,
      "channel": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "email_noti": true,
      "id": 1,
      "inbox": 1,
      "last_msg": "string",
      "local_id": "string",
      "members": [
        {}
      ],
      "muted": true,
      "op": "string",
      "read": 1,
      "replied": true,
      "status": "string",
      "super": 1,
      "target": "string",
      "unread": true,
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigned` | number |  |
| `blocked` | boolean |  |
| `channel` | string |  |
| `created` | date |  |
| `email_noti` | boolean |  |
| `id` | number |  |
| `inbox` | number |  |
| `last_msg` | string |  |
| `local_id` | string |  |
| `members` | array<object> |  |
| `muted` | boolean |  |
| `op` | string |  |
| `read` | number |  |
| `replied` | boolean |  |
| `status` | string |  |
| `super` | number |  |
| `target` | string |  |
| `unread` | boolean |  |
| `updated` | date |  |

## Native endpoint

Through the native Heymarket SMS API, this operation is `POST /v1/conversations` (base URL `https://api.heymarket.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-conversations.md) for the provider-specific parameters and requirements.

