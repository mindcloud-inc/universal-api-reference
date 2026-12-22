# YNAB: List Scheduled Transactions

Retrieves scheduled transactions from a YNAB plan.

```
POST https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-scheduled-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YNAB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-scheduled-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-scheduled-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `planId` | string | yes | The id of the plan. You can also use last-used. |
| `lastKnowledgeOfServer` | number | no | Only include entities changed since this server knowledge value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountName": "Ava Chen",
      "amount": 1,
      "amountFormatted": "string",
      "categoryName": "Ava Chen",
      "dateNext": "2026-05-07T12:00:00.000Z",
      "deleted": true,
      "frequency": "string",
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
| `accountName` | string | The account name. |
| `amount` | number | The scheduled transaction amount in milliunits. |
| `amountFormatted` | string | The scheduled transaction amount formatted for display. |
| `categoryName` | string | The category name when present. |
| `dateNext` | date | The next scheduled date. |
| `deleted` | boolean | Whether the scheduled transaction has been deleted. |
| `frequency` | string | The scheduled transaction frequency. |
| `id` | string | The YNAB scheduled transaction ID. |
| `payeeName` | string | The payee name when present. |

## Native endpoint

Through the native YNAB API, this operation is `GET /plans/:planId/scheduled_transactions` (base URL `https://api.ynab.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scheduled-transactions.md) for the provider-specific parameters and requirements.

