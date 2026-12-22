# Action1: List Automation Schedules

Retrieves automation schedules from Action1 for an organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-automation-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-automation-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-automation-schedules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string"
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
| `orgId` | string | yes | Action1 organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": "string",
      "endpoints": "string",
      "id": "string",
      "last_instance": "string",
      "last_run": "string",
      "name": "Ava Chen",
      "next_run": "string",
      "retry_minutes": "string",
      "self": "string",
      "settings": "string",
      "settings_timezone": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | string |  |
| `endpoints` | string |  |
| `id` | string |  |
| `last_instance` | string |  |
| `last_run` | string |  |
| `name` | string |  |
| `next_run` | string |  |
| `retry_minutes` | string |  |
| `self` | string |  |
| `settings` | string |  |
| `settings_timezone` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /automations/schedules/:orgId` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-automation-schedules.md) for the provider-specific parameters and requirements.

