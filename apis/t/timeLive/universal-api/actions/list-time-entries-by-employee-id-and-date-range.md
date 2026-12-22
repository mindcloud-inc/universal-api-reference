# TimeLive: List Time Entries By Employee Id And Date Range

Retrieves time entries from TimeLive by employee and date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeLive/actions/list-time-entries-by-employee-id-and-date-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeLive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeLive/actions/list-time-entries-by-employee-id-and-date-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employeeId": "string",
    "endDate": "string",
    "startDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeLive/actions/list-time-entries-by-employee-id-and-date-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employeeId": "string",
      "endDate": "string",
      "startDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeeId` | string | yes | Account employee id for the time entry range lookup. |
| `endDate` | string | yes | Range end date in YYYY-MM-DD format. |
| `startDate` | string | yes | Range start date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Message` | string |  |

## Native endpoint

Through the native TimeLive API, this operation is `GET /Timesheets/TimeEntriesByEmployeeIdAndDateRange/:employeeId/:startDate/:endDate` (base URL `https://mindcloudtl.livetecs.com/classic/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-entries-by-employee-id-and-date-range.md) for the provider-specific parameters and requirements.

