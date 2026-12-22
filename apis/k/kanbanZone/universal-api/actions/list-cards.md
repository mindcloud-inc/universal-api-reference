# Kanban Zone: List Cards

Retrieves cards from Kanban Zone.

```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanZone/actions/list-cards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kanban Zone `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanZone/actions/list-cards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "board": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanZone/actions/list-cards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "board": "string"
    },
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
| `board` | string | yes | The board public ID. |
| `includeArchived` | boolean | no | Include archived cards in the response. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `columns` | string | no | Comma-separated list of column IDs. |
| `daysSinceLastUpdate` | number | no | Filter by cards updated within the last N days. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cards": [
        {}
      ],
      "count": 1,
      "errors": {},
      "hasMore": true,
      "totalAvailable": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cards` | array<object> |  |
| `count` | number |  |
| `errors` | object |  |
| `hasMore` | boolean |  |
| `totalAvailable` | number |  |

## Native endpoint

Through the native Kanban Zone API, this operation is `GET /cards` (base URL `https://integrations.kanbanzone.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-cards.md) for the provider-specific parameters and requirements.

