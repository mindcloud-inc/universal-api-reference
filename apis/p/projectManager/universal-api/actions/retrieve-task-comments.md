# ProjectManager: Retrieve Task Comments

Retrieves task comments from ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-task-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-task-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "22222222-2222-2222-2222-222222222222"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-task-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "22222222-2222-2222-2222-222222222222"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | The unique ID number of the task to retrieve comments Example: `22222222-2222-2222-2222-222222222222`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorId": "string",
      "authorName": "Ava Chen",
      "createDate": "string",
      "discussionCommentId": "string",
      "emoji": {
        "name": "Ava Chen",
        "userIds": [
          "string"
        ]
      },
      "files": {
        "id": "string",
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "id": "string",
      "modifyDate": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorId` | string |  |
| `authorName` | string |  |
| `createDate` | string |  |
| `discussionCommentId` | string |  |
| `emoji.name` | string |  |
| `emoji.userIds` | array<string> |  |
| `files.id` | string |  |
| `files.name` | string |  |
| `files.url` | string |  |
| `id` | string |  |
| `modifyDate` | string |  |
| `text` | string |  |

## Native endpoint

Through the native ProjectManager API, this operation is `GET /api/data/tasks/:taskId/comments` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-task-comments.md) for the provider-specific parameters and requirements.

