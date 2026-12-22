# MyHR: Move Employee Time Off Request To Trashbox



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/move-employee-time-off-request-to-trashbox/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/move-employee-time-off-request-to-trashbox/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/move-employee-time-off-request-to-trashbox/run', {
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
      "success": {
        "code": 1,
        "message": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success.code` | number |  |
| `success.message` | string |  |

## Native endpoint

Through the native MyHR API, this operation is `DELETE /employee_timeoff_requests/:employee_timeoff_request_pid` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-employee-time-off-request-to-trashbox.md) for the provider-specific parameters and requirements.

