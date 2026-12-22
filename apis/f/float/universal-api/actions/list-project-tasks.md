# Float: List Project Tasks

Retrieves project tasks from Float.

```
POST https://connect.mindcloud.co/v2/universal/apps/float/actions/list-project-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Float `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/float/actions/list-project-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/float/actions/list-project-tasks/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "billable": 1,
      "budget": {},
      "countLoggedTime": 1,
      "countTasks": 1,
      "created": "string",
      "modified": "string",
      "phaseId": 1,
      "projectId": 1,
      "taskMetaId": 1,
      "taskName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable` | number |  |
| `budget` | object |  |
| `countLoggedTime` | number |  |
| `countTasks` | number |  |
| `created` | string |  |
| `modified` | string |  |
| `phaseId` | number |  |
| `projectId` | number |  |
| `taskMetaId` | number |  |
| `taskName` | string |  |

## Native endpoint

Through the native Float API, this operation is `GET /project-tasks` (base URL `https://api.float.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-tasks.md) for the provider-specific parameters and requirements.

