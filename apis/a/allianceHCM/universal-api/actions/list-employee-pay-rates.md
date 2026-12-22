# Alliance HCM: List Employee Pay Rates



```
POST https://connect.mindcloud.co/v2/universal/apps/allianceHCM/actions/list-employee-pay-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alliance HCM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allianceHCM/actions/list-employee-pay-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyCode": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allianceHCM/actions/list-employee-pay-rates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyCode": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyCode` | list<string> | yes |  |
| `employeeId` | string | no | Optional. Use id from an employee or change record. Leave empty to list rates for all employees in the chosen company. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rateCode` | string | no | Optional. Enter a known rate code such as Base, or leave empty to include every pay rate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cc1": "string",
      "cc2": "string",
      "cc3": "string",
      "cc4": "string",
      "cc5": "string",
      "changeReason": "string",
      "co": "string",
      "effectiveDate": "2026-05-07T12:00:00.000Z",
      "endDate": "2026-05-07T12:00:00.000Z",
      "guidfield": "string",
      "id": "string",
      "jobCode": "string",
      "lastChange": "2026-05-07T12:00:00.000Z",
      "lastChangeUser": "string",
      "notes": "string",
      "paygrade": "string",
      "rate": 1,
      "rateCode": "string",
      "ratePer": "string",
      "salary": 1,
      "shift": "string",
      "startDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cc1` | string |  |
| `cc2` | string |  |
| `cc3` | string |  |
| `cc4` | string |  |
| `cc5` | string |  |
| `changeReason` | string |  |
| `co` | string |  |
| `effectiveDate` | date |  |
| `endDate` | date |  |
| `guidfield` | string |  |
| `id` | string |  |
| `jobCode` | string |  |
| `lastChange` | date |  |
| `lastChangeUser` | string |  |
| `notes` | string |  |
| `paygrade` | string |  |
| `rate` | number |  |
| `rateCode` | string |  |
| `ratePer` | string |  |
| `salary` | number |  |
| `shift` | string |  |
| `startDate` | date |  |

## Native endpoint

Through the native Alliance HCM API, this operation is `POST /load` (base URL `https://api2.hralliance.net/AllPayRestData.svc/json`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-employee-pay-rates.md) for the provider-specific parameters and requirements.

