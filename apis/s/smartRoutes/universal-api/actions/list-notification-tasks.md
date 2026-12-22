# SmartRoutes: List Notification Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-notification-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartRoutes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-notification-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-notification-tasks/run', {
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
| `updatedAtMin` | date | no | Only return notification tasks updated on or after this timestamp. |
| `status` | string | no | Filter notification tasks by status. |
| `type` | string | no | Filter notification tasks by type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "message": "string",
      "order": {},
      "scheduled_date": "string",
      "sent_date": "string",
      "status": "string",
      "subject": "string",
      "template": {},
      "to": "string",
      "visit": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `message` | string |  |
| `order` | object |  |
| `scheduled_date` | string |  |
| `sent_date` | string |  |
| `status` | string |  |
| `subject` | string |  |
| `template` | object |  |
| `to` | string |  |
| `visit` | object |  |

## Native endpoint

Through the native SmartRoutes API, this operation is `GET /notification-tasks` (base URL `https://api.smartroutes.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notification-tasks.md) for the provider-specific parameters and requirements.

