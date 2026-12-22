# Conveyor: List Interactions By Connection

Retrieves interactions for a connection from Conveyor.

```
POST https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-interactions-by-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conveyor `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-interactions-by-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-interactions-by-connection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionId": "string"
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
| `connectionId` | string | yes | Connection identifier. |
| `type` | string | no | Interaction type filter. |
| `createdAtStart` | date | no | Start of created-at date range. |
| `createdAtEnd` | date | no | End of created-at date range. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "interactions": [
        {
          "connection": {},
          "content": "string",
          "created_at": "2026-05-07T12:00:00.000Z",
          "email": "ava@example.com",
          "id": "string",
          "type": "string"
        }
      ],
      "page": 1,
      "per_page": 1,
      "total_pages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `interactions` | array<object> |  |
| `interactions[].connection` | object |  |
| `interactions[].content` | string |  |
| `interactions[].created_at` | date |  |
| `interactions[].email` | string |  |
| `interactions[].id` | string |  |
| `interactions[].type` | string |  |
| `page` | number |  |
| `per_page` | number |  |
| `total_pages` | number |  |

## Native endpoint

Through the native Conveyor API, this operation is `GET /v2/interactions/connections/:connection_id` (base URL `https://api.conveyor.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-interactions-by-connection.md) for the provider-specific parameters and requirements.

