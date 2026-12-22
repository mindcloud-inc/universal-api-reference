# Kiwili: Get Invoice Payment Details

Retrieves details for an invoice payment in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-invoice-payment-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-invoice-payment-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoice_payment_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-invoice-payment-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoice_payment_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoice_payment_id` | number | yes | The Kiwili invoice payment ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Amount": 1,
      "Id": 1,
      "InvoiceId": 1,
      "Number": "string",
      "PaymentDate": "string",
      "TypeId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Amount` | number |  |
| `Id` | number |  |
| `InvoiceId` | number |  |
| `Number` | string |  |
| `PaymentDate` | string |  |
| `TypeId` | number |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /invoicepayment/:invoice_payment_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice-payment-details.md) for the provider-specific parameters and requirements.

