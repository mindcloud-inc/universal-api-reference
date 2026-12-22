# Front: List Conversation Followers

Retrieves a list of conversation followers from Front.

```
POST https://connect.mindcloud.co/v2/universal/apps/front/actions/list-conversation-followers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Front `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/front/actions/list-conversation-followers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "cnv_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/front/actions/list-conversation-followers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "cnv_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes | The conversation ID. Example: `cnv_123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "isAdmin": true,
      "isAvailable": true,
      "isBlocked": true,
      "lastName": "Chen",
      "links": {
        "related": {
          "conversations": "https://example.com",
          "inboxes": "https://example.com"
        },
        "self": "https://example.com"
      },
      "type": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `isAdmin` | boolean |  |
| `isAvailable` | boolean |  |
| `isBlocked` | boolean |  |
| `lastName` | string |  |
| `links.related.conversations` | string |  |
| `links.related.inboxes` | string |  |
| `links.self` | string |  |
| `type` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Front API, this operation is `GET /conversations/:conversation_id/followers` (base URL `https://api2.frontapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-followers.md) for the provider-specific parameters and requirements.

