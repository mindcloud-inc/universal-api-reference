# PickFu: List Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PickFu `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/list-projects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/list-projects/run', {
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
| `bookmarked` | boolean | no | Filter to bookmarked projects only. |
| `archived` | boolean | no | Filter to archived projects only. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "bookmarked": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "goal": "string",
      "id": "string",
      "name": "Ava Chen",
      "surveys": [
        {}
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `bookmarked` | boolean |  |
| `createdAt` | date |  |
| `description` | string |  |
| `goal` | string |  |
| `id` | string |  |
| `name` | string |  |
| `surveys` | array<object> |  |
| `updatedAt` | date |  |
| `url` | string |  |
| `user` | object |  |

## Native endpoint

Through the native PickFu API, this operation is `GET /projects` (base URL `https://api.pickfu.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

