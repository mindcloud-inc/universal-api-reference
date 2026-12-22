# PiAPI/Kling: List User Task History



```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIKling/actions/list-user-task-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Kling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIKling/actions/list-user-task-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIKling/actions/list-user-task-history/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number. PiAPI starts paging at 1. |
| `pageSize` | number | no | Number of history records to return. PiAPI defaults to 10 and allows up to 100. |
| `model` | string | no | Filter history to one PiAPI model. Use kling for Kling tasks. Default: `kling`. |
| `startTime` | number | no | Unix timestamp in seconds. Return tasks created at or after this time. |
| `endTime` | number | no | Unix timestamp in seconds. Return tasks created at or before this time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "action": "string",
      "apiKeyId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "detail": {},
      "fixed": true,
      "id": 1,
      "serviceMode": "string",
      "status": "string",
      "taskId": "string",
      "taskModel": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "usage": 1,
      "usageType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number | Owning PiAPI account identifier. |
| `action` | string | Task action type. |
| `apiKeyId` | number | PiAPI API key identifier that created the task. |
| `createdAt` | date | History record creation timestamp. |
| `deletedAt` | date | History record deletion timestamp when present. |
| `detail` | object | Failure or detail payload from PiAPI. |
| `fixed` | boolean | Whether the record was marked fixed by PiAPI. |
| `id` | number | PiAPI history row identifier. |
| `serviceMode` | string | Service mode used for the task. |
| `status` | string | Recorded task status. |
| `taskId` | string | Referenced PiAPI task identifier. |
| `taskModel` | string | Provider model name. |
| `updatedAt` | date | History record update timestamp. |
| `usage` | number | Consumed usage amount. |
| `usageType` | string | Billing usage unit. |

## Native endpoint

Through the native PiAPI/Kling API, this operation is `GET /api/open/tasks/histories` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-task-history.md) for the provider-specific parameters and requirements.

