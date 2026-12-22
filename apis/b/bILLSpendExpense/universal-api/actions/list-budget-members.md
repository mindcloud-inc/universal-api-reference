# BILL Spend & Expense: List Budget Members

Retrieves members for a budget in BILL Spend & Expense.

```
POST https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/list-budget-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BILL Spend & Expense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/list-budget-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "budgetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/list-budget-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "budgetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `budgetId` | list | yes | BILL-generated ID or UUID of the budget. |
| `max` | number | no | Maximum number of results to return. |
| `nextPage` | string | no | Next page token returned by the previous list response. |
| `prevPage` | string | no | Previous page token returned by the previous list response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "budgetRole": "string",
      "limit": 1,
      "name": "Ava Chen",
      "recurring": true,
      "recurringLimit": 1,
      "retired": true,
      "shareBudgetFunds": true,
      "spent": 1,
      "userId": "string",
      "userUuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `budgetRole` | string |  |
| `limit` | number |  |
| `name` | string |  |
| `recurring` | boolean |  |
| `recurringLimit` | number |  |
| `retired` | boolean |  |
| `shareBudgetFunds` | boolean |  |
| `spent` | number |  |
| `userId` | string |  |
| `userUuid` | string |  |

## Native endpoint

Through the native BILL Spend & Expense API, this operation is `GET spend/budgets/:budgetId/members` (base URL `https://gateway.{{credentials.environment}}.bill.com/connect/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-budget-members.md) for the provider-specific parameters and requirements.

