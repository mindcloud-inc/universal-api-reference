# Freshsales Classic: View a Task

Retrieves a task from Freshsales Classic.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/view-a-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/view-a-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/view-a-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedDate": "string",
      "createdAt": "string",
      "createrId": 1,
      "description": "string",
      "dueDate": "string",
      "hasMultipleEmails": true,
      "id": 1,
      "isLinkedinType": true,
      "outcomeId": 1,
      "ownerId": 1,
      "status": 1,
      "targetables": [
        {}
      ],
      "targetablesWithEmail": [
        {}
      ],
      "taskTypeId": 1,
      "title": "string",
      "updatedAt": "string",
      "updaterId": 1,
      "userIds": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedDate` | string |  |
| `createdAt` | string |  |
| `createrId` | number |  |
| `description` | string |  |
| `dueDate` | string |  |
| `hasMultipleEmails` | boolean |  |
| `id` | number |  |
| `isLinkedinType` | boolean |  |
| `outcomeId` | number |  |
| `ownerId` | number |  |
| `status` | number |  |
| `targetables` | array<object> |  |
| `targetablesWithEmail` | array<object> |  |
| `taskTypeId` | number |  |
| `title` | string |  |
| `updatedAt` | string |  |
| `updaterId` | number |  |
| `userIds` | array<number> |  |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /tasks/:id` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-a-task.md) for the provider-specific parameters and requirements.

