# Documentum: Get Workflow Task Status



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-workflow-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-workflow-task-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "repositoryName": "d2repo",
    "processName": "Review Process",
    "processId": "4d00000180001234",
    "taskName": "Review Task",
    "taskId": "4a00000180005678"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-workflow-task-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "repositoryName": "d2repo",
      "processName": "Review Process",
      "processId": "4d00000180001234",
      "taskName": "Review Task",
      "taskId": "4a00000180005678"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `repositoryName` | string | yes | Documentum repository name. Example: `d2repo`. |
| `processName` | string | yes | Name of the dm_workflow process. Example: `Review Process`. |
| `processId` | string | yes | r_object_id of the dm_workflow process. Example: `4d00000180001234`. |
| `taskName` | string | yes | Name of the workflow activity. Example: `Review Task`. |
| `taskId` | string | yes | r_object_id of the dmi_queue_item task. Example: `4a00000180005678`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "links": [
        {
          "href": "https://example.com",
          "rel": "https://example.com"
        }
      ],
      "status": "string",
      "title": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Task identifier. |
| `links[].href` | string | Task link URL. |
| `links[].rel` | string | Task link relation. |
| `status` | string | Workflow task status. |
| `title` | string | Task title. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Documentum API, this operation is `GET /repositories/{repositoryName}/processes/{processName}/{processId}/{taskName}/{taskId}/status` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-task-status.md) for the provider-specific parameters and requirements.

