# Seven: List Groups

Retrieves groups from Seven.

```
POST https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "limit": 1,
    "offset": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "limit": 1,
      "offset": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | yes | Limit the number of groups returned. |
| `offset` | number | yes | The starting point from which the list should be displayed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "created": "2026-05-07T12:00:00.000Z",
        "id": 1,
        "members_count": 1,
        "name": "Ava Chen"
      },
      "pagingMetadata": {
        "count": 1,
        "has_more": true,
        "limit": 1,
        "offset": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data.created` | date |  |
| `data.id` | number |  |
| `data.members_count` | number |  |
| `data.name` | string |  |
| `pagingMetadata` | object |  |
| `pagingMetadata.count` | number |  |
| `pagingMetadata.has_more` | boolean |  |
| `pagingMetadata.limit` | number |  |
| `pagingMetadata.offset` | number |  |
| `pagingMetadata.total` | number |  |

## Native endpoint

Through the native Seven API, this operation is `GET /groups` (base URL `https://gateway.seven.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

