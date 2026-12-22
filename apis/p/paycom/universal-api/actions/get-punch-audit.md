# Paycom: Get Punch Audit

The Get method returns historical information for an employee's punches in a given date range. This method defaults to the current pay period of the employee. Date range may not exceed 30 days.

```
POST https://connect.mindcloud.co/v2/universal/apps/paycom/actions/get-punch-audit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paycom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paycom/actions/get-punch-audit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eecode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paycom/actions/get-punch-audit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eecode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `audittype` | list | no |  |
| `eecode` | string | yes |  |
| `startdate` | date | no | This is the start date of the request in UNIX format. |
| `enddate` | date | no | This is the end date of the request in UNIX format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "errorCount": 1,
      "errors": [
        "string"
      ],
      "records": 1,
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string |  |
| `errorCount` | number |  |
| `errors[]` | string |  |
| `records` | number |  |
| `result` | boolean |  |

## Native endpoint

Through the native Paycom API, this operation is `GET api/v1/employee/:eecode/punchaudit` (base URL `https://api.paycomonline.net/v4/rest/index.php/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-punch-audit.md) for the provider-specific parameters and requirements.

