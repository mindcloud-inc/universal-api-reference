# Bridgit Bench: List Account Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/list-account-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridgit Bench `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/list-account-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/list-account-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
| `id` | number | yes | The Account ID |
| `relativeDate` | date | no | Optional paramater used to calculate date based properties. If not provided, it is set to today's date in UTC. |
| `projectIds` | number | no | (Optional) Filter task(s) to contain tasks that match the projectIds passed in. Accepts multiple values as an array. |
| `projectState` | list<string> | no | (Optional) Filters the result by the state of the project the role is on One of: `Active`, `All`, `Canceled`, `Complete`, `Lost`, `Pursuit`, `Upcoming`. Default: `All`. |
| `taskIds` | string | no | (Optional) Filters the result to contain tasks that match the taskIds passed in. Works as an AND with filledState and roleNameIds Accepts multiple values as an array. |
| `filledState` | list<number> | no | (Optional) Filters the result by the filled state of the roles One of: `0`, `1`, `2`. Default: `2`. |
| `roleIds` | number | no | (Optional) Filters the result to contain roles that match the ids passed in. Works as an AND with filledState and roleNameIds Accepts multiple values as an array. |
| `roleNameIds` | number | no | (Optional) Filters the result to contain roles that match the ids passed in. Works as an AND with filledState and roleIds Accepts multiple values as an array. |
| `roleState` | list<string> | no | (Optional) Filters the result by the state of the role dates: Current, Upcoming, Past, or All One of: `All`, `Current`, `Past`, `Upcoming`. Default: `All`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridgit Bench API returns.

## Native endpoint

Through the native Bridgit Bench API, this operation is `GET /rp/api/v1/Accounts/:id/tasks` (base URL `https://bench.gobridgit.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-account-tasks.md) for the provider-specific parameters and requirements.

