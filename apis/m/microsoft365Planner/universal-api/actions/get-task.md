# Microsoft 365 Planner: Get Task



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "01gzSlKkIUSUl6DF_EilrmQAKDhh"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Planner/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "01gzSlKkIUSUl6DF_EilrmQAKDhh"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | Planner task ID to retrieve. Example: `01gzSlKkIUSUl6DF_EilrmQAKDhh`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucketId": "string",
      "dueDateTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "percentComplete": 1,
      "planId": "string",
      "priority": 1,
      "startDateTime": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucketId` | string |  |
| `dueDateTime` | date |  |
| `id` | string |  |
| `percentComplete` | number |  |
| `planId` | string |  |
| `priority` | number |  |
| `startDateTime` | date |  |
| `title` | string |  |

## Native endpoint

Through the native Microsoft 365 Planner API, this operation is `GET /v1.0/planner/tasks/{{taskId}}` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

