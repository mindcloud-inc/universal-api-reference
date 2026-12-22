# CallTrackingMetrics: List Users

Retrieves users for an account from CallTrackingMetrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallTrackingMetrics `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-users/run', {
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
| `email` | string | no | Filter users by email address. |
| `filter` | string | no | Filter users by status or scope. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextPage": 1,
      "page": 1,
      "perPage": 1,
      "previousPage": 1,
      "totalEntries": 1,
      "totalPages": 1,
      "users": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPage` | number |  |
| `page` | number |  |
| `perPage` | number |  |
| `previousPage` | number |  |
| `totalEntries` | number |  |
| `totalPages` | number |  |
| `users[]` | array<object> |  |
| `users[].accountId` | number |  |
| `users[].email` | string |  |
| `users[].firstName` | string |  |
| `users[].id` | string |  |
| `users[].language` | string |  |
| `users[].lastName` | string |  |
| `users[].liveCalls[]` | array |  |
| `users[].role` | string |  |
| `users[].status` | string |  |
| `users[].uid` | number |  |
| `users[].url` | string |  |
| `users[].useFilterV2` | boolean |  |

## Native endpoint

Through the native CallTrackingMetrics API, this operation is `GET /accounts/:accountId/users.json` (base URL `https://api.calltrackingmetrics.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

