# YNAB: List Month Money Movements

Retrieves money movements for a month in YNAB.

```
POST https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-month-money-movements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YNAB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-month-money-movements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string",
    "month": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-month-money-movements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string",
      "month": "string"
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
| `month` | string | yes | The plan month in YYYY-MM-DD format or current. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "amountCurrency": 1,
      "amountFormatted": "string",
      "fromCategoryId": "string",
      "id": "string",
      "moneyMovementGroupId": "string",
      "month": "2026-05-07T12:00:00.000Z",
      "movedAt": "2026-05-07T12:00:00.000Z",
      "note": "string",
      "performedByUserId": "string",
      "toCategoryId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | The money movement amount in milliunits. |
| `amountCurrency` | number | The currency-adjusted money movement amount. |
| `amountFormatted` | string | The formatted money movement amount. |
| `fromCategoryId` | string | The source category ID, when present. |
| `id` | string | The money movement ID. |
| `moneyMovementGroupId` | string | The money movement group ID, when present. |
| `month` | date | The money movement month, when present. |
| `movedAt` | date | When the money movement was processed on the server, when present. |
| `note` | string | The money movement note, when present. |
| `performedByUserId` | string | The user who performed the money movement, when present. |
| `toCategoryId` | string | The destination category ID, when present. |

## Native endpoint

Through the native YNAB API, this operation is `GET /plans/:planId/months/:month/money_movements` (base URL `https://api.ynab.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-month-money-movements.md) for the provider-specific parameters and requirements.

