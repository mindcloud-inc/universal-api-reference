# YNAB: List Category Transactions

Retrieves transactions for a category in YNAB.

```
POST https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-category-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YNAB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-category-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string",
    "categoryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-category-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string",
      "categoryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `planId` | string | yes | The id of the plan. You can also use last-used or default when enabled. |
| `categoryId` | string | yes | The id of the category. |
| `sinceDate` | date | no | Only include transactions on or after this date. |
| `type` | string | no | Only include transactions of the specified type. |
| `lastKnowledgeOfServer` | number | no | Only include changes since this server knowledge value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountName": "Ava Chen",
      "amount": 1,
      "amountFormatted": "string",
      "approved": true,
      "categoryName": "Ava Chen",
      "cleared": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "deleted": true,
      "id": "string",
      "payeeName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountName` | string | The account name, when present. |
| `amount` | number | The transaction amount in milliunits. |
| `amountFormatted` | string | The formatted transaction amount. |
| `approved` | boolean | Whether the transaction is approved. |
| `categoryName` | string | The category name, when present. |
| `cleared` | string | The transaction cleared state. |
| `date` | date | The transaction date. |
| `deleted` | boolean | Whether the transaction has been deleted. |
| `id` | string | The transaction ID. |
| `payeeName` | string | The payee name, when present. |

## Native endpoint

Through the native YNAB API, this operation is `GET /plans/:planId/categories/:categoryId/transactions` (base URL `https://api.ynab.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-category-transactions.md) for the provider-specific parameters and requirements.

