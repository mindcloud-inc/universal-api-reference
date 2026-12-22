# BILL Spend & Expense: Delete Budget Member

Deletes an existing budget member from BILL Spend & Expense.

```
POST https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/delete-budget-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BILL Spend & Expense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/delete-budget-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "budgetId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/delete-budget-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "budgetId": "string",
      "userId": "string"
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
| `userId` | list | yes | BILL-generated ID or UUID of the user. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BILL Spend & Expense API returns.

## Native endpoint

Through the native BILL Spend & Expense API, this operation is `DELETE spend/budgets/:budgetId/members/:userId` (base URL `https://gateway.{{credentials.environment}}.bill.com/connect/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-budget-member.md) for the provider-specific parameters and requirements.

