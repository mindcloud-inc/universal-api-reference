# Queue: Update Timesheet

Updates an existing timesheet in Queue.

```
POST https://connect.mindcloud.co/v2/universal/apps/queue/actions/update-timesheet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queue/actions/update-timesheet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "timesheetId": "string",
    "taskId": "string",
    "duration": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queue/actions/update-timesheet/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "timesheetId": "string",
      "taskId": "string",
      "duration": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timesheetId` | string | yes |  |
| `taskId` | string | yes |  |
| `notes` | string | no |  |
| `duration` | number | yes | Duration of the timesheet in milliseconds |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billable": true,
      "billableRate": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "duration": 1,
      "elapsedTime": 1,
      "endTime": "2026-05-07T12:00:00.000Z",
      "finished": true,
      "formattedDuration": "string",
      "hourlyRate": "https://example.com",
      "id": "string",
      "isActive": true,
      "notes": "string",
      "project": {},
      "shortFormattedDuration": {},
      "startTime": "2026-05-07T12:00:00.000Z",
      "task": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable` | boolean |  |
| `billableRate` | number |  |
| `createdAt` | date |  |
| `duration` | number |  |
| `elapsedTime` | number |  |
| `endTime` | date |  |
| `finished` | boolean |  |
| `formattedDuration` | string |  |
| `hourlyRate` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `notes` | string |  |
| `project` | object |  |
| `shortFormattedDuration` | object |  |
| `startTime` | date |  |
| `task` | object |  |
| `updatedAt` | date |  |
| `user` | object |  |

## Native endpoint

Through the native Queue API, this operation is `PATCH timesheets/:timesheet_id` (base URL `https://app.usequeue.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-timesheet.md) for the provider-specific parameters and requirements.

