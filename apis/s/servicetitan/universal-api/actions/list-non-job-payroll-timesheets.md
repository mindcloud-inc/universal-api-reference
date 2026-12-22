# ServiceTitan: List Non-Job Payroll Timesheets

Retrieves non-job payroll timesheets from ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-non-job-payroll-timesheets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-non-job-payroll-timesheets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-non-job-payroll-timesheets/run', {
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
| `active` | list | no | One of: `Any`, `False`, `True`. Default: `Any`. |
| `employeeId` | number | no |  |
| `pageSize` | number | no | Default: `500`. |
| `employeeType` | list | no | One of: `Employee`, `Technician`. Default: `Technician`. Example: `Technician/Employee`. |
| `createdBefore` | string | no |  |
| `createdOnOrAfter` | string | no |  |
| `modifiedOnOrAfter` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "createdOn": "string",
      "employeeId": 1,
      "employeeType": "string",
      "endedOn": "string",
      "id": 1,
      "modifiedOn": "string",
      "startedOn": "string",
      "timesheetCodeId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `createdOn` | string |  |
| `employeeId` | number |  |
| `employeeType` | string |  |
| `endedOn` | string |  |
| `id` | number |  |
| `modifiedOn` | string |  |
| `startedOn` | string |  |
| `timesheetCodeId` | number |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET payroll/v2/tenant/{{credentials.tenant}}/non-job-timesheets` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-non-job-payroll-timesheets.md) for the provider-specific parameters and requirements.

