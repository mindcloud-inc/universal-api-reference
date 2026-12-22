# Workday: Update Timesheet Entry

Update an existing worker time block in Workday Time Tracking for a specific worker and time block ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/workday/actions/update-timesheet-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workday/actions/update-timesheet-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workerId": "string",
    "timesheetEntryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workday/actions/update-timesheet-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workerId": "string",
      "timesheetEntryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workerId` | string | yes | The Workday ID of the worker whose time block will be updated. |
| `timesheetEntryId` | string | yes | The Workday ID of the worker time block to update. |
| `calendarDate` | date | no | Required for hourly entry together with Reported Quantity. |
| `reportedQuantity` | number | no | Required for hourly entry together with Calendar Date. |
| `inTime` | date | no | Required for in/out entry together with Out Time, In Time Zone ID, and Out Time Zone ID. |
| `outTime` | date | no | Required for in/out entry together with In Time, In Time Zone ID, and Out Time Zone ID. |
| `inTimeZone` | object | no | Reference object for the in time zone. |
| `inTimeZone.id` | string | no | The Workday ID for the selected in time zone reference. |
| `outTimeZone` | object | no | Reference object for the out time zone. |
| `outTimeZone.id` | string | no | The Workday ID for the selected out time zone reference. |
| `timeEntryCode` | object | no | Reference object for the selected time entry code. |
| `timeEntryCode.id` | string | no | The Workday ID for the selected time entry code reference. |
| `project` | object | no | Reference object for the selected project. |
| `project.id` | string | no | The Workday ID for the selected project reference. |
| `projectPlanTask` | object | no | Reference object for the selected project plan task. |
| `projectPlanTask.id` | string | no | The Workday ID for the selected project plan task reference. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Workday API returns.

## Native endpoint

Through the native Workday API, this operation is `PATCH workers/:ID/workerTimeBlock/:subresourceID` (base URL `{{credentials.restAPIBaseURL}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-timesheet-entry.md) for the provider-specific parameters and requirements.

