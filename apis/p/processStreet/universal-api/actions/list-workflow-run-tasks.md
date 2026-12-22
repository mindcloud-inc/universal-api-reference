# Process Street: List Workflow Run Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-workflow-run-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Street `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-workflow-run-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowRunId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-workflow-run-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowRunId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowRunId` | string | yes | The ID of the workflow run. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hidden": true,
      "id": "string",
      "links": [
        {}
      ],
      "name": "Ava Chen",
      "status": "string",
      "stopped": true,
      "taskType": "string",
      "updatedBy": {},
      "updatedDate": "2026-05-07T12:00:00.000Z",
      "workflowRunId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hidden` | boolean |  |
| `id` | string |  |
| `links` | array<object> |  |
| `name` | string |  |
| `status` | string |  |
| `stopped` | boolean |  |
| `taskType` | string |  |
| `updatedBy` | object |  |
| `updatedDate` | date |  |
| `workflowRunId` | string |  |

## Native endpoint

Through the native Process Street API, this operation is `GET /workflow-runs/:workflowRunId/tasks` (base URL `https://public-api.process.st/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflow-run-tasks.md) for the provider-specific parameters and requirements.

