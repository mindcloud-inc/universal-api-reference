# Peggy Pay: Get Order by Submission Hash

Retrieves an order from Peggy Pay by submission hash.

```
POST https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/get-order-by-submission-hash/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Peggy Pay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/get-order-by-submission-hash/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hash": "abc123submissionhash"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/get-order-by-submission-hash/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hash": "abc123submissionhash"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hash` | string | yes | Submission hash (`peggyHash`) from a Peggy Pay redirect or webhook. Example: `abc123submissionhash`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Amount": 1,
      "AmountEx": 1,
      "AmountVat": 1,
      "Customer": {},
      "Description": "string",
      "Hash": "string",
      "InvoiceNumber": "string",
      "OrderLines": [
        {}
      ],
      "PaymentDate": "2026-05-07T12:00:00.000Z",
      "PaymentType": "string",
      "Status": "string",
      "VatAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Amount` | number | Order amount in minor units as returned by Peggy Pay. |
| `AmountEx` | number | Order amount excluding VAT. |
| `AmountVat` | number | Order VAT amount. |
| `Customer` | object | Customer details associated with the order. |
| `Description` | string | Order description. |
| `Hash` | string | Peggy Pay order hash. |
| `InvoiceNumber` | string | Invoice number associated with the order. |
| `OrderLines` | array<object> | Order line records. |
| `PaymentDate` | date | Payment date. |
| `PaymentType` | string | Order payment type. |
| `Status` | string | Order status. |
| `VatAmount` | number | VAT percentage or amount returned by Peggy Pay. |

## Native endpoint

Through the native Peggy Pay API, this operation is `GET Formbuilder.Submissions.getOrder` (base URL `https://www.peggypay.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-by-submission-hash.md) for the provider-specific parameters and requirements.

