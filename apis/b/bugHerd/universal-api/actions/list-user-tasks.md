# BugHerd: List User Tasks

Retrieves tasks for a BugHerd user.

```
POST https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/list-user-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BugHerd `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/list-user-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/list-user-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | The BugHerd user ID. |
| `updatedSince` | string | no | Return tasks updated after this timestamp. |
| `createdSince` | string | no | Return tasks created after this timestamp. |
| `priority` | string | no | Filter tasks by BugHerd priority. |
| `tag` | string | no | Filter tasks by tag. |
| `assignedToId` | number | no | Filter tasks assigned to a specific user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "userTasks": [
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
| `id` | number |  |
| `name` | string |  |
| `userTasks` | array<object> |  |

## Native endpoint

Through the native BugHerd API, this operation is `GET users/:user_id/tasks.json` (base URL `https://www.bugherd.com/api_v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-tasks.md) for the provider-specific parameters and requirements.

