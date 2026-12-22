# Toggl Track: Update Task

Updates an existing task in Toggl Track.

```
POST https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/update-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toggl Track `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/update-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1,
    "projectId": 1,
    "taskId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/update-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1,
      "projectId": 1,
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
| `workspaceId` | list<number> | yes |  |
| `projectId` | list<number> | yes |  |
| `taskId` | list<number> | yes |  |
| `name` | string | no |  |
| `active` | boolean | no |  |
| `estimatedSeconds` | number | no |  |
| `userId` | number | no |  |
| `externalReference` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "at": "string",
      "estimatedSeconds": {},
      "id": 1,
      "name": "Ava Chen",
      "projectId": 1,
      "recurring": true,
      "serverDeletedAt": {},
      "trackedSeconds": 1,
      "userId": {},
      "workspaceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `at` | string |  |
| `estimatedSeconds` | object |  |
| `id` | number |  |
| `name` | string |  |
| `projectId` | number |  |
| `recurring` | boolean |  |
| `serverDeletedAt` | object |  |
| `trackedSeconds` | number |  |
| `userId` | object |  |
| `workspaceId` | number |  |

## Native endpoint

Through the native Toggl Track API, this operation is `PUT /api/v9/workspaces/:workspace_id/projects/:project_id/tasks/:task_id` (base URL `https://api.track.toggl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-task.md) for the provider-specific parameters and requirements.

