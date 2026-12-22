# ProProfs Project: List Subtasks

Retrieves a list of subtasks from ProProfs Project.

```
POST https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/list-subtasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProProfs Project `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/list-subtasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/list-subtasks/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | no | Filter subtasks by parent task ID. |
| `teamId` | string | no | Filter subtasks by team ID. |
| `userId` | string | no | Filter subtasks by user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "active": "string",
          "archived": "string",
          "billableHours": 1,
          "billed": 1,
          "color": "string",
          "completed": "string",
          "dateCompleted": "string",
          "dateCreated": "string",
          "dateModified": "string",
          "description": "string",
          "dueDate": "string",
          "estimatedCost": "string",
          "estimatedHours": "string",
          "fixedPrice": "string",
          "hourlyRate": "https://example.com",
          "important": "string",
          "notes": "string",
          "notifications": "string",
          "ongoing": "string",
          "price": "string",
          "progress": "string",
          "projectId": "string",
          "projectName": "Ava Chen",
          "recurring": "string",
          "startDate": "string",
          "subtaskId": "string",
          "subtaskName": "Ava Chen",
          "subtaskOrder": "string",
          "tags": "string",
          "taskId": "string",
          "taskName": "Ava Chen",
          "trackedSeconds": "string",
          "userId": "string",
          "users": [
            {
              "userId": "string",
              "userName": "Ava Chen"
            }
          ]
        }
      ],
      "paging": {
        "limit": 1,
        "offset": 1,
        "totalRecords": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].active` | string |  |
| `data[].archived` | string |  |
| `data[].billableHours` | number |  |
| `data[].billed` | number |  |
| `data[].color` | string |  |
| `data[].completed` | string |  |
| `data[].dateCompleted` | string |  |
| `data[].dateCreated` | string |  |
| `data[].dateModified` | string |  |
| `data[].description` | string |  |
| `data[].dueDate` | string |  |
| `data[].estimatedCost` | string |  |
| `data[].estimatedHours` | string |  |
| `data[].fixedPrice` | string |  |
| `data[].hourlyRate` | string |  |
| `data[].important` | string |  |
| `data[].notes` | string |  |
| `data[].notifications` | string |  |
| `data[].ongoing` | string |  |
| `data[].price` | string |  |
| `data[].progress` | string |  |
| `data[].projectId` | string |  |
| `data[].projectName` | string |  |
| `data[].recurring` | string |  |
| `data[].startDate` | string |  |
| `data[].subtaskId` | string |  |
| `data[].subtaskName` | string |  |
| `data[].subtaskOrder` | string |  |
| `data[].tags` | string |  |
| `data[].taskId` | string |  |
| `data[].taskName` | string |  |
| `data[].trackedSeconds` | string |  |
| `data[].userId` | string |  |
| `data[].users[].userId` | string |  |
| `data[].users[].userName` | string |  |
| `paging.limit` | number |  |
| `paging.offset` | number |  |
| `paging.totalRecords` | number |  |

## Native endpoint

Through the native ProProfs Project API, this operation is `GET /subtasks` (base URL `https://api.projectbubble.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subtasks.md) for the provider-specific parameters and requirements.

