# STEL Order: List Ordinary Invoice Receipts

Retrieves a list of ordinary invoice receipts from STEL Order.

```
POST https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-ordinary-invoice-receipts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STEL Order `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-ordinary-invoice-receipts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTELOrder/actions/list-ordinary-invoice-receipts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "account-id": 1,
      "account-path": "string",
      "amount": 1,
      "bank-account-id": 1,
      "bank-account-path": "string",
      "creator-id": 1,
      "creator-path": "string",
      "currency-code": "string",
      "currency-rate": 1,
      "deleted": true,
      "full-reference": "string",
      "id": 1,
      "original-element-id": "string",
      "original-element-path": "string",
      "paid": true,
      "paid-employee-id": 1,
      "paid-employee-path": "string",
      "path": "string",
      "payment-date": "string",
      "payment-option-id": 1,
      "payment-option-path": "string",
      "payment-term-date": "string",
      "sepa-generated": true,
      "settled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account-id` | number |  |
| `account-path` | string |  |
| `amount` | number |  |
| `bank-account-id` | number |  |
| `bank-account-path` | string |  |
| `creator-id` | number |  |
| `creator-path` | string |  |
| `currency-code` | string |  |
| `currency-rate` | number |  |
| `deleted` | boolean |  |
| `full-reference` | string |  |
| `id` | number |  |
| `original-element-id` | string |  |
| `original-element-path` | string |  |
| `paid` | boolean |  |
| `paid-employee-id` | number |  |
| `paid-employee-path` | string |  |
| `path` | string |  |
| `payment-date` | string |  |
| `payment-option-id` | number |  |
| `payment-option-path` | string |  |
| `payment-term-date` | string |  |
| `sepa-generated` | boolean |  |
| `settled` | boolean |  |

## Native endpoint

Through the native STEL Order API, this operation is `GET /ordinaryInvoiceReceipts` (base URL `https://app.stelorder.com/app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-ordinary-invoice-receipts.md) for the provider-specific parameters and requirements.

