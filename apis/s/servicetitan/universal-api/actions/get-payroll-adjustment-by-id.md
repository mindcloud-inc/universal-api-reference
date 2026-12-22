# ServiceTitan: Get Payroll Adjustment By Id

Retrieves a payroll adjustment from ServiceTitan by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-payroll-adjustment-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-payroll-adjustment-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "employeeType": "Employee"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-payroll-adjustment-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "employeeType": "Employee"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |
| `employeeType` | list<string> | yes | One of: `Employee`, `Technician`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "activityCodeId": 1,
      "amount": 1,
      "businessUnitId": 1,
      "createdOn": "2026-05-07T12:00:00.000Z",
      "employeeId": 1,
      "employeeType": "string",
      "hours": 1,
      "id": 1,
      "invoiceId": 1,
      "memo": "string",
      "modifiedOn": "2026-05-07T12:00:00.000Z",
      "postedOn": "2026-05-07T12:00:00.000Z",
      "quantity": 1,
      "rate": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `activityCodeId` | number |  |
| `amount` | number |  |
| `businessUnitId` | number |  |
| `createdOn` | date |  |
| `employeeId` | number |  |
| `employeeType` | string |  |
| `hours` | number |  |
| `id` | number |  |
| `invoiceId` | number |  |
| `memo` | string |  |
| `modifiedOn` | date |  |
| `postedOn` | date |  |
| `quantity` | number |  |
| `rate` | number |  |
| `type` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET payroll/v2/tenant/{{credentials.tenant}}/payroll-adjustments/:id` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payroll-adjustment-by-id.md) for the provider-specific parameters and requirements.

