# Documentum: Update Workflow Task Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/update-workflow-task-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/update-workflow-task-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "repositoryName": "d2repo",
    "processName": "Review Process",
    "processId": "4d00000180001234",
    "taskName": "Review Task",
    "taskId": "4a00000180005678",
    "properties": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/update-workflow-task-notes/run', {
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
      "taskId": "4a00000180005678",
      "properties": "[object Object]"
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
| `properties` | object | yes | JSON note payload, for example task_note. Example: `[object Object]`. |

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
      "message": "string",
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
| `id` | string | Task note identifier. |
| `links[].href` | string | Task note link URL. |
| `links[].rel` | string | Task note link relation. |
| `message` | string | Task note response message. |
| `title` | string | Task note title. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Documentum API, this operation is `PUT /repositories/{repositoryName}/processes/{processName}/{processId}/{taskName}/{taskId}/notes` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workflow-task-notes.md) for the provider-specific parameters and requirements.

