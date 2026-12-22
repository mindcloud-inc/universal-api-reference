# Planfix: List Task Comments

Retrieves comments for a task in Planfix.

```
POST https://connect.mindcloud.co/v2/universal/apps/planfix/actions/list-task-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planfix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planfix/actions/list-task-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planfix/actions/list-task-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Task identifier to read comments for. |
| `fields` | string | no | Comma-delimited comment fields to return. Default: `id,description`. |
| `pageSize` | number | no | Number of comments to return. Default: `100`. |
| `offset` | number | no | Comment list offset. Default: `0`. |
| `typeList` | string | no | Comment list type to return. Default: `Comments`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | number |  |

## Native endpoint

Through the native Planfix API, this operation is `POST /task/:id/comments/list` (base URL `{{credentials.accountBaseUrl}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-comments.md) for the provider-specific parameters and requirements.

