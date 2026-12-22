# BugHerd: List Taskboard Tasks

Retrieves taskboard tasks from a BugHerd project.

```
POST https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/list-taskboard-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BugHerd `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/list-taskboard-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "511891"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/list-taskboard-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "511891"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | number | yes | Example: `511891`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedToId": 1,
      "assigneeIds": [
        1
      ],
      "closedAt": "2026-05-07T12:00:00.000Z",
      "columnId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "dueAt": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "id": 1,
      "localTaskId": 1,
      "priorityId": 1,
      "projectId": 1,
      "requesterEmail": "ava@example.com",
      "requesterId": 1,
      "status": "string",
      "statusId": 1,
      "tagNames": [
        "Ava Chen"
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedToId` | number |  |
| `assigneeIds[]` | number |  |
| `closedAt` | date |  |
| `columnId` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `dueAt` | date |  |
| `externalId` | string |  |
| `id` | number |  |
| `localTaskId` | number |  |
| `priorityId` | number |  |
| `projectId` | number |  |
| `requesterEmail` | string |  |
| `requesterId` | number |  |
| `status` | string |  |
| `statusId` | number |  |
| `tagNames[]` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native BugHerd API, this operation is `GET projects/:project_id/tasks/taskboard.json` (base URL `https://www.bugherd.com/api_v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-taskboard-tasks.md) for the provider-specific parameters and requirements.

