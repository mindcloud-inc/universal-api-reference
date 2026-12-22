# Parallel Web Systems: Retrieve Task Group



```
POST https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-task-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Parallel Web Systems `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-task-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskgroupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/retrieve-task-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskgroupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskgroupId` | string | yes | The Parallel task group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "status": {
        "is_active": true,
        "modified_at": "2026-05-07T12:00:00.000Z",
        "num_task_runs": 1,
        "status_message": "string"
      },
      "taskgroup_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Task group creation timestamp. |
| `status.is_active` | boolean | Whether the task group is active. |
| `status.modified_at` | date | Last task group status update timestamp. |
| `status.num_task_runs` | number | Number of runs in the task group. |
| `status.status_message` | string | Task group status message. |
| `taskgroup_id` | string | Task group identifier. |

## Native endpoint

Through the native Parallel Web Systems API, this operation is `GET /v1beta/tasks/groups/:taskgroup_id` (base URL `https://api.parallel.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-task-group.md) for the provider-specific parameters and requirements.

