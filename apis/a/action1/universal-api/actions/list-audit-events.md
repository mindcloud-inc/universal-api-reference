# Action1: List Audit Events

Retrieves audit trail events from Action1.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-audit-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-audit-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-audit-events/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "event": "string",
      "id": "string",
      "objectName": "Ava Chen",
      "objectUrl": "https://example.com",
      "orgId": "string",
      "orgName": "Ava Chen",
      "self": "string",
      "statusMessage": "string",
      "timestamp": "string",
      "type": "string",
      "userId": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `event` | string |  |
| `id` | string |  |
| `objectName` | string |  |
| `objectUrl` | string |  |
| `orgId` | string |  |
| `orgName` | string |  |
| `self` | string |  |
| `statusMessage` | string |  |
| `timestamp` | string |  |
| `type` | string |  |
| `userId` | string |  |
| `userName` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /audit/events` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-audit-events.md) for the provider-specific parameters and requirements.

