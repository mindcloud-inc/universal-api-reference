# ADP: List Payroll Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-payroll-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ADP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-payroll-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-payroll-groups/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "payCycleCode": {
        "code": "string"
      },
      "payPeriods": [
        {
          "expectedPayDate": "string",
          "payPeriodEndDate": "string",
          "payPeriodID": "string",
          "payPeriodStartDate": "string",
          "payPeriodStatus": {
            "code": "string"
          }
        }
      ],
      "payrollGroupCode": "string",
      "payScheduleID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `payCycleCode.code` | string |  |
| `payPeriods[].expectedPayDate` | string |  |
| `payPeriods[].payPeriodEndDate` | string |  |
| `payPeriods[].payPeriodID` | string |  |
| `payPeriods[].payPeriodStartDate` | string |  |
| `payPeriods[].payPeriodStatus.code` | string |  |
| `payrollGroupCode` | string |  |
| `payScheduleID` | string |  |

## Native endpoint

Through the native ADP API, this operation is `GET payroll/v1/pay-schedule/payroll-groups` (base URL `https://api.adp.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payroll-groups.md) for the provider-specific parameters and requirements.

