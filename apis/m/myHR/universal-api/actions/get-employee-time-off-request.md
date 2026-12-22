# MyHR: Get Employee Time Off Request



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-employee-time-off-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-employee-time-off-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employeeTimeoffRequestPid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-employee-time-off-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employeeTimeoffRequestPid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeeTimeoffRequestPid` | string | yes | The employee time off request PID. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
        "foreignKey": "string",
        "isPartial": true,
        "object": "string",
        "pid": "string"
      },
      "endDate": "string",
      "numHours": "string",
      "object": "string",
      "pid": "string",
      "startDate": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyTimeoffReason.dateCreation` | string |  |
| `companyTimeoffReason.dateLastAction` | string |  |
| `companyTimeoffReason.dateLastUpdate` | string |  |
| `companyTimeoffReason.label` | string |  |
| `companyTimeoffReason.object` | string |  |
| `companyTimeoffReason.pid` | string |  |
| `dateCreation` | string |  |
| `dateLastAction` | string |  |
| `dateLastUpdate` | string |  |
| `employee.foreignKey` | string |  |
| `employee.isPartial` | boolean |  |
| `employee.object` | string |  |
| `employee.pid` | string |  |
| `endDate` | string |  |
| `numHours` | string |  |
| `object` | string |  |
| `pid` | string |  |
| `startDate` | string |  |
| `status` | string |  |

## Native endpoint

Through the native MyHR API, this operation is `GET /employee_timeoff_requests/:employee_timeoff_request_pid` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-time-off-request.md) for the provider-specific parameters and requirements.

