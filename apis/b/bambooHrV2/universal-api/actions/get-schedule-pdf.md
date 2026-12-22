# BambooHR: Get Schedule PDF

Retrieves schedule pdf from BambooHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/bambooHrV2/actions/get-schedule-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BambooHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bambooHrV2/actions/get-schedule-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "startYmd": "2026-05-07T12:00:00.000Z",
    "endYmd": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bambooHrV2/actions/get-schedule-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "startYmd": "2026-05-07T12:00:00.000Z",
      "endYmd": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The schedule ID |
| `startYmd` | date | yes | Start date in YYYY-MM-DD format |
| `endYmd` | date | yes | End date in YYYY-MM-DD format |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupBy` | list<string> | no | Group employees by this field One of: `department`, `division`, `jobTitle`, `location`, `team`. |
| `employeeIds` | string | no | Filter by employee IDs. Pass the string "null" as an element to include open shifts. Accepts multiple values as an array. |
| `includeEmployeesWithoutShifts` | boolean | no | Whether to include employees who have no shifts in the date range Default: `false`. |
| `includeHolidays` | boolean | no | Whether to include holidays in the PDF Default: `false`. |
| `includeTimeOff` | boolean | no | Whether to include time-off entries in the PDF Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BambooHR API returns.

## Native endpoint

Through the native BambooHR API, this operation is `GET /v1/scheduling/schedules/:id/pdf` (base URL `https://{{credentials.companyDomain}}.bamboohr.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schedule-pdf.md) for the provider-specific parameters and requirements.

