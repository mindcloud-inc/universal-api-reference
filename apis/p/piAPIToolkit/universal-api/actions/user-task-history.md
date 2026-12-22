# PiAPI/Toolkit: User Task History

Retrieves user task history from PiAPI/Toolkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIToolkit/actions/user-task-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Toolkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIToolkit/actions/user-task-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIToolkit/actions/user-task-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "account_id": 1,
      "action": "string",
      "api_key_id": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "detail": {
        "model": "string",
        "task_id": "string",
        "workflow_type": "string"
      },
      "fixed": true,
      "id": 1,
      "service_mode": "string",
      "status": "string",
      "task_id": "string",
      "task_model": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "usage": 1,
      "usage_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | number |  |
| `action` | string |  |
| `api_key_id` | number |  |
| `created_at` | date |  |
| `detail.model` | string |  |
| `detail.task_id` | string |  |
| `detail.workflow_type` | string |  |
| `fixed` | boolean |  |
| `id` | number |  |
| `service_mode` | string |  |
| `status` | string |  |
| `task_id` | string |  |
| `task_model` | string |  |
| `updated_at` | date |  |
| `usage` | number |  |
| `usage_type` | string |  |

## Native endpoint

Through the native PiAPI/Toolkit API, this operation is `GET /api/open/tasks/histories` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/user-task-history.md) for the provider-specific parameters and requirements.

