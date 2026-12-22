# GanttPRO: List Project Comments

Retrieves comments for a specific GanttPRO project.

```
POST https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GanttPRO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project identifier used to list project comments. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "is_removed": 1,
      "projectId": 1,
      "taskId": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {},
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `content` | string |  |
| `createdAt` | date |  |
| `id` | number |  |
| `is_removed` | number |  |
| `projectId` | number |  |
| `taskId` | number |  |
| `updatedAt` | date |  |
| `user` | object |  |
| `userId` | number |  |

## Native endpoint

Through the native GanttPRO API, this operation is `GET /comments/getByProjectId` (base URL `https://api.ganttpro.com/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-comments.md) for the provider-specific parameters and requirements.

