# Wrike: List Task Comments

Finds comments on a Wrike task.

```
POST https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-task-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wrike `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-task-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-task-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `taskId` | string | yes | Wrike task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorId": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "direction": "string",
      "emailSubject": "ava@example.com",
      "folderId": "string",
      "id": "string",
      "taskId": "string",
      "text": "string",
      "type": "string",
      "updatedDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorId` | string |  |
| `createdDate` | date |  |
| `direction` | string |  |
| `emailSubject` | string |  |
| `folderId` | string |  |
| `id` | string |  |
| `taskId` | string |  |
| `text` | string |  |
| `type` | string |  |
| `updatedDate` | date |  |

## Native endpoint

Through the native Wrike API, this operation is `GET /tasks/:taskId/comments` (base URL `https://{{credentials.accessTokenRequest.host}}/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-comments.md) for the provider-specific parameters and requirements.

