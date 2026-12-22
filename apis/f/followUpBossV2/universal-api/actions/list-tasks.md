# Follow Up Boss: List Tasks

Retrieves tasks from Follow Up Boss.

```
POST https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Follow Up Boss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/list-tasks/run', {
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
      "metadata": {
        "collection": "string",
        "limit": 1,
        "next": {},
        "nextLink": {},
        "offset": 1,
        "total": 1
      },
      "tasks": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metadata` | object |  |
| `metadata.collection` | string |  |
| `metadata.limit` | number |  |
| `metadata.next` | object |  |
| `metadata.nextLink` | object |  |
| `metadata.offset` | number |  |
| `metadata.total` | number |  |
| `tasks[]` | array<object> |  |
| `tasks[].assignedTo` | string |  |
| `tasks[].assignedUserId` | number |  |
| `tasks[].completed` | object |  |
| `tasks[].created` | string |  |
| `tasks[].createdBy` | string |  |
| `tasks[].createdById` | number |  |
| `tasks[].dueDate` | object |  |
| `tasks[].dueDateTime` | object |  |
| `tasks[].externalCalendarId` | object |  |
| `tasks[].externalTaskLink` | object |  |
| `tasks[].id` | number |  |
| `tasks[].isCompleted` | number |  |
| `tasks[].name` | string |  |
| `tasks[].personId` | number |  |
| `tasks[].remindSecondsBefore` | object |  |
| `tasks[].type` | string |  |
| `tasks[].updated` | string |  |
| `tasks[].updatedBy` | string |  |
| `tasks[].updatedById` | number |  |

## Native endpoint

Through the native Follow Up Boss API, this operation is `GET tasks` (base URL `https://api.followupboss.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

