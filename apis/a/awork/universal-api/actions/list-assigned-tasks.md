# Awork: List Assigned Tasks

Retrieves assigned tasks from Awork.

```
POST https://connect.mindcloud.co/v2/universal/apps/awork/actions/list-assigned-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Awork `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/awork/actions/list-assigned-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/awork/actions/list-assigned-tasks/run', {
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
| `inProgress` | boolean | no | Whether to return only tasks currently in progress. |
| `assignedOnFrom` | string | no | The start date and time for filtering by assignment date. If set, tasks are returned only when the assignment date is greater or equal than this value. Example: `2026-03-20T00:00:00Z`. |
| `assignedOnTo` | string | no | The end date and time for filtering by assignment date. If set, tasks are returned only when the assignment date is less or equal than this value. Example: `2026-03-27T00:00:00Z`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Awork API returns.

## Native endpoint

Through the native Awork API, this operation is `GET /me/assignedtasks` (base URL `https://api.awork.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assigned-tasks.md) for the provider-specific parameters and requirements.

