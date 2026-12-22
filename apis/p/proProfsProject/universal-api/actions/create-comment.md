# ProProfs Project: Create Comment

Creates a new comment in ProProfs Project.

```
POST https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/create-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProProfs Project `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/create-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "comment": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/create-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "comment": "string",
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `comment` | string | yes | The comment text. |
| `projectId` | string | yes | The project ID that will own the comment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "commentId": "string",
      "dateCreated": "string",
      "dateModified": "string",
      "filename": "Ava Chen",
      "filepath": "string",
      "note": "string",
      "parentId": "string",
      "projectId": "string",
      "subtaskId": "string",
      "taskId": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `commentId` | string |  |
| `dateCreated` | string |  |
| `dateModified` | string |  |
| `filename` | string |  |
| `filepath` | string |  |
| `note` | string |  |
| `parentId` | string |  |
| `projectId` | string |  |
| `subtaskId` | string |  |
| `taskId` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native ProProfs Project API, this operation is `POST /comments/{{project_id}}` (base URL `https://api.projectbubble.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-comment.md) for the provider-specific parameters and requirements.

