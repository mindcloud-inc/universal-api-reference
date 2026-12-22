# Paylocity: Get Employee Shifts



```
POST https://connect.mindcloud.co/v2/universal/apps/paylocity/actions/get-employee-shifts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paylocity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paylocity/actions/get-employee-shifts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string",
    "employeeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paylocity/actions/get-employee-shifts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "string",
      "employeeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include` | string | no | breaks, segments, note |
| `filter` | string | no | - fields: startDateTime, positionKey - operators: eq, in, lt, gt, le, ge, and, or - example: startDateTime gt '2024-12-01' and startDateTime le '2025-01-25' |
| `companyId` | string | yes |  |
| `employeeId` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Paylocity API returns.

## Native endpoint

Through the native Paylocity API, this operation is `GET apiHub/scheduling/v1/companies/:companyId/employees/:employeeId/shifts` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-shifts.md) for the provider-specific parameters and requirements.

