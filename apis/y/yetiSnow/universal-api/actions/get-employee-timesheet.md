# Yeti Snow: Get Employee Timesheet



```
POST https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-employee-timesheet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yeti Snow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-employee-timesheet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-employee-timesheet/run', {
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
| `timesheetId` | string | no | Employee timesheet identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end_time": "2026-05-07T12:00:00.000Z",
      "hours_worked": 1,
      "id": "string",
      "start_time": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end_time` | date | Timesheet end time. |
| `hours_worked` | number | Hours worked in the timesheet. |
| `id` | string | Timesheet identifier. |
| `start_time` | date | Timesheet start time. |

## Native endpoint

Through the native Yeti Snow API, this operation is `GET report/employee_timesheet/show` (base URL `https://sandbox_api.yetisoftware.com/api/en/public_access/1715`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-timesheet.md) for the provider-specific parameters and requirements.

