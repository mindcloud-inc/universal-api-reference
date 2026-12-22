# Rillion Prime Pay: List Payment Audit Logs



```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-audit-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Pay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-audit-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchReferenceId": "RillionPay2",
    "referenceType": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-audit-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchReferenceId": "RillionPay2",
      "referenceType": "string"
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
| `searchReferenceId` | string | yes | Reference ID to search for in payment audit logs. Example: `RillionPay2`. |
| `referenceType` | list<string> | yes | Reference type to search for in payment audit logs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auditLogs": [
        {
          "data": [
            {
              "action": "string",
              "date": "string",
              "details": "string",
              "newState": "string",
              "previousState": {},
              "username": "Ava Chen"
            }
          ],
          "referenceId": "string",
          "totalPages": 1,
          "totalRecords": 1
        }
      ],
      "pageIndex": 1,
      "pageSize": 1,
      "referenceType": "string",
      "searchReferenceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auditLogs[].data[].action` | string |  |
| `auditLogs[].data[].date` | string |  |
| `auditLogs[].data[].details` | string |  |
| `auditLogs[].data[].newState` | string |  |
| `auditLogs[].data[].previousState` | object |  |
| `auditLogs[].data[].username` | string |  |
| `auditLogs[].referenceId` | string |  |
| `auditLogs[].totalPages` | number |  |
| `auditLogs[].totalRecords` | number |  |
| `pageIndex` | number |  |
| `pageSize` | number |  |
| `referenceType` | string |  |
| `searchReferenceId` | string |  |

## Native endpoint

Through the native Rillion Prime Pay API, this operation is `GET /payment/audit` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payment-audit-logs.md) for the provider-specific parameters and requirements.

