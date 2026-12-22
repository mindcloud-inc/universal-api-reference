# Todoist: Create Task

Creates a new task in Todoist.

```
POST https://connect.mindcloud.co/v2/universal/apps/todoist/actions/create-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Todoist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/todoist/actions/create-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/todoist/actions/create-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes |  |
| `description` | string | no |  |
| `projectId` | string | no |  |
| `sectionId` | string | no |  |
| `parentId` | string | no |  |
| `order` | number | no |  |
| `labels` | list<string> | no |  |
| `priority` | number | no |  |
| `assigneeId` | number | no |  |
| `dueString` | string | no |  |
| `dueDate` | date | no |  |
| `dueDatetime` | date | no |  |
| `dueLang` | string | no |  |
| `duration` | number | no |  |
| `durationUnit` | string | no |  |
| `deadlineDate` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedAt": "2026-05-07T12:00:00.000Z",
      "checked": true,
      "content": "string",
      "description": "string",
      "due": {},
      "id": "string",
      "isDeleted": true,
      "labels": [
        "string"
      ],
      "parentId": "string",
      "priority": 1,
      "projectId": "string",
      "sectionId": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedAt` | date |  |
| `checked` | boolean |  |
| `content` | string |  |
| `description` | string |  |
| `due` | object |  |
| `id` | string |  |
| `isDeleted` | boolean |  |
| `labels` | array<string> |  |
| `parentId` | string |  |
| `priority` | number |  |
| `projectId` | string |  |
| `sectionId` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Todoist API, this operation is `POST /api/v1/tasks` (base URL `https://api.todoist.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-task.md) for the provider-specific parameters and requirements.

