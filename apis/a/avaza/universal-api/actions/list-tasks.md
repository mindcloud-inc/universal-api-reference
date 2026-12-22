# Avaza: List Tasks

Retrieves tasks from Avaza.

```
POST https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avaza `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-tasks/run', {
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
| `updatedafter` | date | no | Optional filter to records updated after a specific date. |
| `iscomplete` | boolean | no | Optional filter to only display tasks linked to a Task Status where isComplete=false, or where isComplete=true |
| `projectid` | number | no | Optional filter to only display tasks belonging to a specific ProjectID |
| `taskstatuscode` | string | no | Optional filter to only display tasks with a specific status |
| `taskprioritycode` | string | no | Optional filter to only display tasks with a specific priority |
| `duedatefrom` | date | no | Optional filter to only display tasks with a Due Date after DueDateFrom |
| `duedateto` | date | no | Optional filter to only display tasks with a Due Date before DueDateTo |
| `assignedtouserids` | list<number> | no | Optional filter to only display tasks with at least one of the provided UserIDs set as the Assigned User. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Avaza API returns.

## Native endpoint

Through the native Avaza API, this operation is `GET /api/Task` (base URL `https://api.avaza.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

