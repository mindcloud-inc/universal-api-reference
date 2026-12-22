# Kanban Tool: Create Comment



```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/create-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kanban Tool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/create-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": 1,
    "content": "Need a review from the design team."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/create-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": 1,
      "content": "Need a review from the design team."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | number | yes | Parent task ID. |
| `content` | string | yes | Comment body. Example: `Need a review from the design team.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | object |  |

## Native endpoint

Through the native Kanban Tool API, this operation is `POST /tasks/:task_id/comments.json` (base URL `https://{{credentials.domain}}.kanbantool.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-comment.md) for the provider-specific parameters and requirements.

