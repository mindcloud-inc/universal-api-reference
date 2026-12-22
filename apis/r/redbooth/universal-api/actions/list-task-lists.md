# Redbooth: List Task Lists

Retrieves task lists from Redbooth.

```
POST https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/list-task-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Redbooth `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/list-task-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/list-task-lists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "archived": true,
      "archived_tasks_count": 1,
      "id": 1,
      "name": "Ava Chen",
      "project_id": 1,
      "tasks_count": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `archived_tasks_count` | number |  |
| `id` | number |  |
| `name` | string |  |
| `project_id` | number |  |
| `tasks_count` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Redbooth API, this operation is `GET /task_lists` (base URL `https://redbooth.com/api/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-lists.md) for the provider-specific parameters and requirements.

