# TMetric: Get Task



```
POST https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TMetric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "taskId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "taskId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Workspace identifier. |
| `taskId` | number | yes | Task identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "creator": {
        "iconUrl": "https://example.com",
        "id": 1,
        "name": "Ava Chen"
      },
      "dueDate": "string",
      "estimatedMinutes": "string",
      "id": 1,
      "isCompleted": true,
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "project": {
        "iconUrl": "https://example.com",
        "id": 1,
        "invoiceMethod": "string",
        "isBillable": true,
        "name": "Ava Chen",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `creator.iconUrl` | string |  |
| `creator.id` | number |  |
| `creator.name` | string |  |
| `dueDate` | string |  |
| `estimatedMinutes` | string |  |
| `id` | number |  |
| `isCompleted` | boolean |  |
| `modified` | date |  |
| `name` | string |  |
| `project.iconUrl` | string |  |
| `project.id` | number |  |
| `project.invoiceMethod` | string |  |
| `project.isBillable` | boolean |  |
| `project.name` | string |  |
| `project.status` | string |  |

## Native endpoint

Through the native TMetric API, this operation is `GET /accounts/:accountId/tasks/:taskId` (base URL `https://app.tmetric.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

