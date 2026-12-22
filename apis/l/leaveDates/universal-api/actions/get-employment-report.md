# Leave Dates: Get Employment Report

Retrieves employment report rows from Leave Dates.

```
POST https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/get-employment-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leave Dates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/get-employment-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/get-employment-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "company": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | string | yes | Company ID |
| `department` | string | no | Department ID |
| `reportType` | string | no | Selected type of the report |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowanceUnit": "string",
      "dateOfBirth": "string",
      "departmentName": "Ava Chen",
      "email": "ava@example.com",
      "employeeCode": "string",
      "endDate": "string",
      "fullName": "Ava Chen",
      "holidayLocation": "string",
      "hoursPerWorkingDay": 1,
      "id": "string",
      "isAdmin": "string",
      "isApprover": "string",
      "jobTitle": "string",
      "startDate": "string",
      "timezone": "string",
      "yearsOfService": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowanceUnit` | string | Allowance unit shown for the employment. |
| `dateOfBirth` | string | Date of birth value when present. |
| `departmentName` | string | Department name shown in the report row. |
| `email` | string | Employment email address. |
| `employeeCode` | string | Employee code shown in the report row. |
| `endDate` | string | Employment end date when present. |
| `fullName` | string | Employment full name from the report row. |
| `holidayLocation` | string | Holiday location shown in the report row. |
| `hoursPerWorkingDay` | number | Hours per working day for the employment. |
| `id` | string | Employment record ID from the report row. |
| `isAdmin` | string | Whether the employment is an admin according to the report row. |
| `isApprover` | string | Whether the employment is an approver according to the report row. |
| `jobTitle` | string | Job title reported for the employment row. |
| `startDate` | string | Employment start date when present. |
| `timezone` | string | Timezone assigned to the employment. |
| `yearsOfService` | string | Years-of-service value when present. |

## Native endpoint

Through the native Leave Dates API, this operation is `GET /reports/employments` (base URL `https://api.leavedates.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employment-report.md) for the provider-specific parameters and requirements.

