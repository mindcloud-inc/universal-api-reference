# YNAB: Get Scheduled Transaction

Retrieves a scheduled transaction from a YNAB plan.

```
POST https://connect.mindcloud.co/v2/universal/apps/ynab/actions/get-scheduled-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YNAB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/get-scheduled-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string",
    "scheduledTransactionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ynab/actions/get-scheduled-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string",
      "scheduledTransactionId": "string"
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
| `scheduledTransactionId` | string | yes | The id of the scheduled transaction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "accountName": "Ava Chen",
      "amount": 1,
      "amountCurrency": 1,
      "amountFormatted": "string",
      "categoryId": "string",
      "categoryName": "Ava Chen",
      "dateFirst": "2026-05-07T12:00:00.000Z",
      "dateNext": "2026-05-07T12:00:00.000Z",
      "deleted": true,
      "flagColor": "string",
      "flagName": "Ava Chen",
      "frequency": "string",
      "id": "string",
      "memo": "string",
      "payeeId": "string",
      "payeeName": "Ava Chen",
      "subtransactions": [
        {}
      ],
      "transferAccountId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | The source account ID. |
| `accountName` | string | The account name. |
| `amount` | number | The scheduled transaction amount in milliunits. |
| `amountCurrency` | number | The currency-adjusted scheduled transaction amount. |
| `amountFormatted` | string | The formatted scheduled transaction amount. |
| `categoryId` | string | The category ID, when present. |
| `categoryName` | string | The category name, when present. |
| `dateFirst` | date | The first scheduled date. |
| `dateNext` | date | The next scheduled date. |
| `deleted` | boolean | Whether the scheduled transaction has been deleted. |
| `flagColor` | string | The scheduled transaction flag color, when present. |
| `flagName` | string | The scheduled transaction flag name, when present. |
| `frequency` | string | The scheduled transaction frequency. |
| `id` | string | The scheduled transaction ID. |
| `memo` | string | The scheduled transaction memo, when present. |
| `payeeId` | string | The payee ID, when present. |
| `payeeName` | string | The payee name, when present. |
| `subtransactions` | array<object> | The scheduled subtransactions. |
| `transferAccountId` | string | The transfer account ID, when present. |

## Native endpoint

Through the native YNAB API, this operation is `GET /plans/:planId/scheduled_transactions/:scheduledTransactionId` (base URL `https://api.ynab.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scheduled-transaction.md) for the provider-specific parameters and requirements.

