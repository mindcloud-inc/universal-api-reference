# GanttPRO: Remove Resource From Task

Removes resources from an existing GanttPRO task.

```
POST https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/remove-resource-from-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GanttPRO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/remove-resource-from-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": 1,
    "resourceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/remove-resource-from-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": 1,
      "resourceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | number | yes | GanttPRO task identifier. |
| `resourceId` | number | yes | Resource identifier or identifiers to remove from the task. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string |  |

## Native endpoint

Through the native GanttPRO API, this operation is `DELETE /tasks/:taskId/assignResource` (base URL `https://api.ganttpro.com/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-resource-from-task.md) for the provider-specific parameters and requirements.

