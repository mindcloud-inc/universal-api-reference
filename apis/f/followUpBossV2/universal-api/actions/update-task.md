# Follow Up Boss: Update Task

Updates an existing task in Follow Up Boss.

```
POST https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/update-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Follow Up Boss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/update-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/update-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The task ID. |
| `name` | string | no |  |
| `type` | string | no |  |
| `dueDate` | date | no |  |
| `assignedUserId` | number | no |  |
| `isCompleted` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedTo": "string",
      "assignedUserId": 1,
      "completed": {},
      "created": "string",
      "createdBy": "string",
      "createdById": 1,
      "dueDate": "string",
      "dueDateTime": {},
      "externalCalendarId": {},
      "externalTaskLink": {},
      "id": 1,
      "isCompleted": 1,
      "name": "Ava Chen",
      "personId": 1,
      "remindSecondsBefore": {},
      "type": "string",
      "updated": "string",
      "updatedBy": "string",
      "updatedById": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedTo` | string |  |
| `assignedUserId` | number |  |
| `completed` | object |  |
| `created` | string |  |
| `createdBy` | string |  |
| `createdById` | number |  |
| `dueDate` | string |  |
| `dueDateTime` | object |  |
| `externalCalendarId` | object |  |
| `externalTaskLink` | object |  |
| `id` | number |  |
| `isCompleted` | number |  |
| `name` | string |  |
| `personId` | number |  |
| `remindSecondsBefore` | object |  |
| `type` | string |  |
| `updated` | string |  |
| `updatedBy` | string |  |
| `updatedById` | number |  |

## Native endpoint

Through the native Follow Up Boss API, this operation is `PUT tasks/:id` (base URL `https://api.followupboss.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-task.md) for the provider-specific parameters and requirements.

