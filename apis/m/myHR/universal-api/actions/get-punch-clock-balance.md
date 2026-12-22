# MyHR: Get Punch Clock Balance



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-punch-clock-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-punch-clock-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employeePid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-punch-clock-balance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employeePid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeePid` | string | yes | The employee PID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "balanceGross": 1,
      "considered": {
        "end": "string",
        "start": "string"
      },
      "considerUntil": "string",
      "period": {
        "end": "string",
        "start": "string"
      },
      "policy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `balanceGross` | number |  |
| `considered.end` | string |  |
| `considered.start` | string |  |
| `considerUntil` | string |  |
| `period.end` | string |  |
| `period.start` | string |  |
| `policy` | string |  |

## Native endpoint

Through the native MyHR API, this operation is `GET /employees/:employee_pid/punch-clock/balance` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-punch-clock-balance.md) for the provider-specific parameters and requirements.

