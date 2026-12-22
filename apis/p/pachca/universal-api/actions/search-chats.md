# Pachca: Search chats



```
POST https://connect.mindcloud.co/v2/universal/apps/pachca/actions/search-chats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pachca `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachca/actions/search-chats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachca/actions/search-chats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Search text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chat_subtype": "string",
      "chat_type": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "member_count": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chat_subtype` | string |  |
| `chat_type` | string |  |
| `created_at` | date |  |
| `id` | number |  |
| `member_count` | number |  |
| `name` | string |  |

## Native endpoint

Through the native Pachca API, this operation is `GET /search/chats` (base URL `https://api.pachca.com/api/shared/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-chats.md) for the provider-specific parameters and requirements.

