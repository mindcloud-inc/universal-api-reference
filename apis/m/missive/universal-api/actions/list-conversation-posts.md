# Missive: List Conversation Posts

Retrieves posts from a Missive conversation.

```
POST https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Missive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-posts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-posts/run', {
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
| `limit` | number | no | Number of posts returned. Default and max 10. |
| `until` | number | no | Unix timestamp used to paginate with the oldest post created_at value from the previous page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": {},
      "conversationIcon": {},
      "createdAt": 1,
      "fromField": {},
      "id": "string",
      "markdown": {},
      "notification": {
        "body": "string",
        "title": "string"
      },
      "references": {},
      "text": "string",
      "username": {},
      "usernameIcon": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | object |  |
| `conversationIcon` | object |  |
| `createdAt` | number |  |
| `fromField` | object |  |
| `id` | string |  |
| `markdown` | object |  |
| `notification.body` | string |  |
| `notification.title` | string |  |
| `references` | object |  |
| `text` | string |  |
| `username` | object |  |
| `usernameIcon` | object |  |

## Native endpoint

Through the native Missive API, this operation is `GET /conversations/:id/posts` (base URL `https://public.missiveapp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-posts.md) for the provider-specific parameters and requirements.

