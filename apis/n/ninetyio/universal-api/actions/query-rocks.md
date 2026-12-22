# Ninety.io: Query Rocks

Retrieves rocks from Ninety.io with optional filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/query-rocks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninety.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/query-rocks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sortField": "string",
    "sortDirection": "string",
    "pageSize": 1,
    "pageIndex": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/query-rocks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sortField": "string",
      "sortDirection": "string",
      "pageSize": 1,
      "pageIndex": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sortField` | string | yes |  |
| `sortDirection` | string | yes |  |
| `pageSize` | number | yes |  |
| `pageIndex` | number | yes |  |
| `teamId` | string | no | Filter Rocks by team Id |
| `userId` | string | no | Filter Rocks by owner user Id |
| `statusCode` | string | no | Filter Rocks by status |
| `levelCode` | string | no | Filter Rocks by level |
| `futureScope` | string | no | Filter by future scope |
| `archived` | boolean | no | True for archived Rocks only, false for active Rocks only |
| `searchText` | string | no | Filter Rocks by title or description text |
| `includeRockGoals` | boolean | no | When true, linked goals are included in the response |
| `userIds` | string | no | Comma-separated list of user Ids to filter Rocks by |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ninety.io API returns.

## Native endpoint

Through the native Ninety.io API, this operation is `POST /v1/rocks/query` (base URL `https://api.public.ninety.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-rocks.md) for the provider-specific parameters and requirements.

