# Clientary: List Tasks

Retrieves tasks from your Clientary account.

```
POST https://connect.mindcloud.co/v2/universal/apps/clientary/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clientary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clientary/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clientary/actions/list-tasks/run', {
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
      "assigneeId": 1,
      "budget": 1,
      "budgetType": "string",
      "clientId": 1,
      "comments": [
        {}
      ],
      "complete": true,
      "completedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isTemplateTask": true,
      "projectId": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "taskGroupId": 1,
      "title": "string",
      "totalCost": 1,
      "totalHours": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigneeId` | number |  |
| `budget` | number |  |
| `budgetType` | string |  |
| `clientId` | number |  |
| `comments` | array<object> |  |
| `complete` | boolean |  |
| `completedAt` | date |  |
| `createdAt` | date |  |
| `description` | string |  |
| `dueDate` | date |  |
| `id` | number |  |
| `isTemplateTask` | boolean |  |
| `projectId` | number |  |
| `startDate` | date |  |
| `taskGroupId` | number |  |
| `title` | string |  |
| `totalCost` | number |  |
| `totalHours` | number |  |
| `updatedAt` | date |  |
| `userId` | number |  |

## Native endpoint

Through the native Clientary API, this operation is `GET /tasks` (base URL `https://{{credentials.subdomain}}.clientary.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

