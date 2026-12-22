# BILL Spend & Expense: List Budgets

Retrieves budgets from BILL Spend & Expense.

```
POST https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/list-budgets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BILL Spend & Expense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/list-budgets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/list-budgets/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | string | no | Filter expression documented by BILL for this list endpoint. |
| `max` | string | no | Maximum number of results to return. |
| `nextPage` | string | no | Next page token returned by the previous list response. |
| `prevPage` | string | no | Previous page token returned by the previous list response. |
| `sort` | string | no | Sort expression documented by BILL for this list endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoAddUsers": true,
      "budgetGroup": true,
      "carryOver": true,
      "currentPeriod": {
        "assigned": 1,
        "limit": 1,
        "overspendBuffer": 1,
        "spent": {
          "cleared": 1,
          "pending": 1,
          "total": 1
        },
        "startDate": "string"
      },
      "default": true,
      "expirationDate": "string",
      "id": "string",
      "limitlessOverspend": true,
      "name": "Ava Chen",
      "receiptRequired": true,
      "recurringInterval": "string",
      "recurringLimit": 1,
      "retired": true,
      "shareFunds": "string",
      "startDate": "string",
      "timezone": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoAddUsers` | boolean |  |
| `budgetGroup` | boolean |  |
| `carryOver` | boolean |  |
| `currentPeriod.assigned` | number |  |
| `currentPeriod.limit` | number |  |
| `currentPeriod.overspendBuffer` | number |  |
| `currentPeriod.spent.cleared` | number |  |
| `currentPeriod.spent.pending` | number |  |
| `currentPeriod.spent.total` | number |  |
| `currentPeriod.startDate` | string |  |
| `default` | boolean |  |
| `expirationDate` | string |  |
| `id` | string |  |
| `limitlessOverspend` | boolean |  |
| `name` | string |  |
| `receiptRequired` | boolean |  |
| `recurringInterval` | string |  |
| `recurringLimit` | number |  |
| `retired` | boolean |  |
| `shareFunds` | string |  |
| `startDate` | string |  |
| `timezone` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native BILL Spend & Expense API, this operation is `GET spend/budgets` (base URL `https://gateway.{{credentials.environment}}.bill.com/connect/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-budgets.md) for the provider-specific parameters and requirements.

