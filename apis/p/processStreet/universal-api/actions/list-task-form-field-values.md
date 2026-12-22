# Process Street: List Task Form Field Values



```
POST https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-task-form-field-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Street `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-task-form-field-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowRunId": "string",
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-task-form-field-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowRunId": "string",
      "taskId": "string"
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
| `taskId` | string | yes | The ID of the task. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "fieldType": "string",
      "id": "string",
      "key": "string",
      "label": "string",
      "links": [
        {}
      ],
      "taskId": "string",
      "workflowRunId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `fieldType` | string |  |
| `id` | string |  |
| `key` | string |  |
| `label` | string |  |
| `links` | array<object> |  |
| `taskId` | string |  |
| `workflowRunId` | string |  |

## Native endpoint

Through the native Process Street API, this operation is `GET /workflow-runs/:workflowRunId/tasks/:taskId/form-fields` (base URL `https://public-api.process.st/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-form-field-values.md) for the provider-specific parameters and requirements.

