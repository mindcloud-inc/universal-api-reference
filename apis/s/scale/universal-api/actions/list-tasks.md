# Scale: List Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/scale/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scale/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scale/actions/list-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | no | Optional batch identifier filter. |
| `batchName` | string | no | Optional batch name filter. |
| `completedAfter` | string | no | Only return tasks completed after this timestamp. |
| `completedBefore` | string | no | Only return tasks completed before this timestamp. |
| `expand` | string | no | Comma-separated fields to expand in the response. |
| `fields` | string | no | Comma-separated properties to include in the task response. |
| `limit` | string | no | Limit the number of tasks returned. |
| `pageToken` | string | no | Pagination token for the next page. |
| `projectId` | string | yes | Scale project identifier. Required in MindCloud for this action. |
| `projectName` | string | no | Optional alternative to Project ID when you want to scope by project name instead. |
| `status` | string | no | Optional task status filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tasks": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tasks` | array<object> | Array of task objects. |

## Native endpoint

Through the native Scale API, this operation is `GET /v2/tasks` (base URL `https://api.scale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

