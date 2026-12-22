# Bridgit Bench: Search Accounts



```
POST https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridgit Bench `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "predicates.accountIds[]": [
      1
    ],
    "predicates.state": "Active",
    "sort.sortBy": "0",
    "sort.direction": "Asc"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "predicates.accountIds[]": [1],
      "predicates.state": "Active",
      "sort.sortBy": "0",
      "sort.direction": "Asc"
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
| `predicates` | object | no |  |
| `predicates.accountIds[]` | array<number> | yes |  |
| `predicates.state` | list<string> | yes | One of: `Active`, `All`, `Deactivated`. |
| `predicates.name` | string | no |  |
| `predicates.organizationId` | string | no |  |
| `predicates.isDemo` | boolean | no |  |
| `sort` | object | no |  |
| `sort.sortBy` | list<number> | yes | One of: `0`, `1`, `2`, `3`, `4`, `5`. |
| `sort.direction` | list<string> | yes | One of: `Asc`, `Desc`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridgit Bench API returns.

## Native endpoint

Through the native Bridgit Bench API, this operation is `POST /rp/api/v1/Accounts/_filter` (base URL `https://bench.gobridgit.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-accounts.md) for the provider-specific parameters and requirements.

