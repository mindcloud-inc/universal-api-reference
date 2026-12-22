# MyHR: List Employee Time Off Request Days



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-time-off-request-days/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-time-off-request-days/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-time-off-request-days/run', {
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
      "date": "string",
      "employeeTimeoffRequest": {
        "companyTimeoffReason": {
          "dateCreation": "string",
          "dateLastAction": "string",
          "dateLastUpdate": "string",
          "label": "string",
          "object": "string",
          "pid": "string"
        },
        "dateCreation": "string",
        "dateLastAction": "string",
        "dateLastUpdate": "string",
        "employee": {
          "isPartial": true,
          "object": "string",
          "pid": "string"
        },
        "endDate": "string",
        "numHours": "string",
        "object": "string",
        "pid": "string",
        "startDate": "string"
      },
      "numHours": "string",
      "object": "string",
      "pid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `employeeTimeoffRequest.companyTimeoffReason.dateCreation` | string |  |
| `employeeTimeoffRequest.companyTimeoffReason.dateLastAction` | string |  |
| `employeeTimeoffRequest.companyTimeoffReason.dateLastUpdate` | string |  |
| `employeeTimeoffRequest.companyTimeoffReason.label` | string |  |
| `employeeTimeoffRequest.companyTimeoffReason.object` | string |  |
| `employeeTimeoffRequest.companyTimeoffReason.pid` | string |  |
| `employeeTimeoffRequest.dateCreation` | string |  |
| `employeeTimeoffRequest.dateLastAction` | string |  |
| `employeeTimeoffRequest.dateLastUpdate` | string |  |
| `employeeTimeoffRequest.employee.isPartial` | boolean |  |
| `employeeTimeoffRequest.employee.object` | string |  |
| `employeeTimeoffRequest.employee.pid` | string |  |
| `employeeTimeoffRequest.endDate` | string |  |
| `employeeTimeoffRequest.numHours` | string |  |
| `employeeTimeoffRequest.object` | string |  |
| `employeeTimeoffRequest.pid` | string |  |
| `employeeTimeoffRequest.startDate` | string |  |
| `numHours` | string |  |
| `object` | string |  |
| `pid` | string |  |

## Native endpoint

Through the native MyHR API, this operation is `GET /employee_timeoff_request_days` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employee-time-off-request-days.md) for the provider-specific parameters and requirements.

