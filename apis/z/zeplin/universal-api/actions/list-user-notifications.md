# Zeplin: List User Notifications

Retrieves a list of user notifications from Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-user-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-user-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/list-user-notifications/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `isRead` | boolean | no | Whether the notification is read or not |
| `type[]` | array<string> | no | Filter by type Example: `?type=project.extension&type=styleguide.extension` |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "actor": {},
      "context": {},
      "id": "string",
      "is_read": true,
      "resource": {},
      "timestamp": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `actor` | object |  |
| `context` | object |  |
| `id` | string |  |
| `is_read` | boolean |  |
| `resource` | object |  |
| `timestamp` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Zeplin API, this operation is `GET /users/me/notifications` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-notifications.md) for the provider-specific parameters and requirements.

