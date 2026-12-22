# CoordinateHQ: Download Task File



```
POST https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/download-task-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoordinateHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/download-task-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "task_id": "string",
    "file_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/download-task-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "task_id": "string",
      "file_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |
| `task_id` | string | yes |  |
| `file_id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customers": [
        {
          "customerId": "string",
          "customerName": "Ava Chen"
        }
      ],
      "entityType": "string",
      "entityUrl": "https://example.com",
      "externalObjectId": {},
      "groupId": "string",
      "lastModifiedDt": "string",
      "projectExternalObjectId": {},
      "projectId": "string",
      "projectName": "Ava Chen",
      "taskAssigneeStakeholderEmailAddress": {},
      "taskAssigneeStakeholderFullName": {},
      "taskAssigneeStakeholderId": {},
      "taskCompletedByEmail": {},
      "taskCompletedByName": {},
      "taskCompletedDt": {},
      "taskDescription": {},
      "taskDueDate": "string",
      "taskGroupTitle": "string",
      "taskId": "string",
      "taskInternal": {},
      "taskStartDate": {},
      "taskStatusCurrent": {},
      "taskStatusCurrentDt": {},
      "taskTitle": "string",
      "vendorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customers[].customerId` | string |  |
| `customers[].customerName` | string |  |
| `entityType` | string |  |
| `entityUrl` | string |  |
| `externalObjectId` | object |  |
| `groupId` | string |  |
| `lastModifiedDt` | string |  |
| `projectExternalObjectId` | object |  |
| `projectId` | string |  |
| `projectName` | string |  |
| `taskAssigneeStakeholderEmailAddress` | object |  |
| `taskAssigneeStakeholderFullName` | object |  |
| `taskAssigneeStakeholderId` | object |  |
| `taskCompletedByEmail` | object |  |
| `taskCompletedByName` | object |  |
| `taskCompletedDt` | object |  |
| `taskDescription` | object |  |
| `taskDueDate` | string |  |
| `taskGroupTitle` | string |  |
| `taskId` | string |  |
| `taskInternal` | object |  |
| `taskStartDate` | object |  |
| `taskStatusCurrent` | object |  |
| `taskStatusCurrentDt` | object |  |
| `taskTitle` | string |  |
| `vendorId` | string |  |

## Native endpoint

Through the native CoordinateHQ API, this operation is `GET /projects/:project_id/task/:task_id/file/:file_id` (base URL `https://app.coordinatehq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-task-file.md) for the provider-specific parameters and requirements.

