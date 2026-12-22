# Bridgit Bench: Search Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridgit Bench `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "predicates.projectState": "Active",
    "predicates.issues": "0",
    "predicates.relativeDate": "2026-05-07T12:00:00.000Z",
    "predicates.includeProjectNumber": true
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "predicates.projectState": "Active",
      "predicates.issues": "0",
      "predicates.relativeDate": "2026-05-07T12:00:00.000Z",
      "predicates.includeProjectNumber": true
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
| `accountId` | number | yes | The Account ID |
| `predicates` | object | no |  |
| `predicates.projectIds[]` | array<number> | no |  |
| `predicates.projectState` | list<string> | yes | One of: `Active`, `All`, `Canceled`, `Complete`, `Lost`, `Pursuit`, `Upcoming`. |
| `predicates.name` | string | no |  |
| `predicates.issues` | list<number> | yes | One of: `0`, `1`, `2`. |
| `predicates.relativeDate` | date | yes |  |
| `predicates.includeProjectNumber` | boolean | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridgit Bench API returns.

## Native endpoint

Through the native Bridgit Bench API, this operation is `POST /rp/api/v1/accounts/:accountId/Projects/_filter` (base URL `https://bench.gobridgit.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-projects.md) for the provider-specific parameters and requirements.

