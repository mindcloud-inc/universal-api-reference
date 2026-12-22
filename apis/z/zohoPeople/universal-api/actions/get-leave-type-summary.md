# Zoho People: Get Leave Type Summary

Retrieves leave type summary from Zoho People.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-leave-type-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho People `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-leave-type-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leaveTypeId": "string",
    "fromDate": "string",
    "toDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-leave-type-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leaveTypeId": "string",
      "fromDate": "string",
      "toDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leaveTypeId` | string | yes | Leave type ID for the summary report. |
| `fromDate` | string | yes | Start date for the report, in the organization date format. |
| `toDate` | string | yes | End date for the report, in the organization date format. |
| `offset` | number | no | Start index for the report rows to fetch. Default: `1`. |
| `limit` | number | no | Optional maximum number of rows to fetch. |
| `employeeZohoIds` | string | no | Optional JSON array of employee erecnos to include. |
| `employeeDepartmentIds` | string | no | Optional JSON array of department IDs to include. |
| `employeeDesignationIds` | string | no | Optional JSON array of designation IDs to include. |
| `employeeLocationIds` | string | no | Optional JSON array of location IDs to include. |
| `employeeRoleIds` | string | no | Optional JSON array of role IDs to include. |
| `employeeStatus` | string | no | Optional JSON array of employee status values such as ACTIVE_USERS or EX_EMPLOYEES. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "booked": 1,
      "closing_balance": 1,
      "employee": {
        "id": "string",
        "name": "Ava Chen",
        "zoho_id": 1
      },
      "encashed": 1,
      "granted": 1,
      "lapsed": 1,
      "lop": 1,
      "opening_balance": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `booked` | number |  |
| `closing_balance` | number |  |
| `employee.id` | string |  |
| `employee.name` | string |  |
| `employee.zoho_id` | number |  |
| `encashed` | number |  |
| `granted` | number |  |
| `lapsed` | number |  |
| `lop` | number |  |
| `opening_balance` | number |  |

## Native endpoint

Through the native Zoho People API, this operation is `GET /api/v3/leave-tracker/reports/leave-type-summary/:leaveTypeId` (base URL `https://people.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-leave-type-summary.md) for the provider-specific parameters and requirements.

