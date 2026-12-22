# Pabbly Subscription Billing: List All Transactions By Invoice Id



```
POST https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-transactions-by-invoice-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pabbly Subscription Billing `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-transactions-by-invoice-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pabblySubscriptionBilling/actions/list-all-transactions-by-invoice-id/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": [
        {
          "planId": "string",
          "productId": "string",
          "referenceId": "string",
          "statusFormatted": "string",
          "subscriptionId": "string",
          "transaction": {
            "amount": 1,
            "amountCapturable": 1,
            "amountDetails": {
              "tip": {
                "amount": 1
              }
            },
            "amountReceived": 1,
            "application": "string",
            "applicationFeeAmount": 1,
            "automaticPaymentMethods": "string",
            "canceledAt": "2026-05-07T12:00:00.000Z",
            "cancellationReason": "string",
            "captureMethod": "string",
            "charges": {
              "data": [
                {
                  "amount": 1,
                  "amountCaptured": 1,
                  "amountRefunded": 1,
                  "id": "string",
                  "object": "string"
                }
              ],
              "object": "string"
            },
            "id": "string",
            "object": "string"
          },
          "typeFormated": "string"
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message[].planId` | string |  |
| `message[].productId` | string |  |
| `message[].referenceId` | string |  |
| `message[].statusFormatted` | string |  |
| `message[].subscriptionId` | string |  |
| `message[].transaction.amount` | number |  |
| `message[].transaction.amountCapturable` | number |  |
| `message[].transaction.amountDetails.tip.amount` | number |  |
| `message[].transaction.amountReceived` | number |  |
| `message[].transaction.application` | string |  |
| `message[].transaction.applicationFeeAmount` | number |  |
| `message[].transaction.automaticPaymentMethods` | string |  |
| `message[].transaction.canceledAt` | date |  |
| `message[].transaction.cancellationReason` | string |  |
| `message[].transaction.captureMethod` | string |  |
| `message[].transaction.charges.data[].amount` | number |  |
| `message[].transaction.charges.data[].amountCaptured` | number |  |
| `message[].transaction.charges.data[].amountRefunded` | number |  |
| `message[].transaction.charges.data[].id` | string |  |
| `message[].transaction.charges.data[].object` | string |  |
| `message[].transaction.charges.object` | string |  |
| `message[].transaction.id` | string |  |
| `message[].transaction.object` | string |  |
| `message[].typeFormated` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Pabbly Subscription Billing API, this operation is `GET /v1/invoices/transactions/:invoiceId` (base URL `https://payments.pabbly.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-all-transactions-by-invoice-id.md) for the provider-specific parameters and requirements.

