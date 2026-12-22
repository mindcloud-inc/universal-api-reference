# Dart: List Task Comments

Retrieves task comments from Dart with pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/dart/actions/list-task-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dart/actions/list-task-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dart/actions/list-task-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | string | no |  |
| `offset` | string | no |  |
| `taskId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "htmlUrl": "https://example.com",
      "id": "string",
      "taskId": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `htmlUrl` | string |  |
| `id` | string |  |
| `taskId` | string |  |
| `text` | string |  |

## Native endpoint

Through the native Dart API, this operation is `GET /comments/list` (base URL `https://app.dartai.com/api/v0/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-comments.md) for the provider-specific parameters and requirements.

