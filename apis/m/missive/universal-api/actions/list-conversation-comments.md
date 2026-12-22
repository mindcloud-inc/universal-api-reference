# Missive: List Conversation Comments

Retrieves comments from a Missive conversation.

```
POST https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Missive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Conversation ID. |
| `limit` | number | no | Number of comments returned. Default and max 10. |
| `until` | number | no | Unix timestamp used to paginate with the oldest comment created_at value from the previous page. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Missive API returns.

## Native endpoint

Through the native Missive API, this operation is `GET /conversations/:id/comments` (base URL `https://public.missiveapp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-comments.md) for the provider-specific parameters and requirements.

