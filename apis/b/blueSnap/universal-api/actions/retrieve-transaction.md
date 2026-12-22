# BlueSnap: Retrieve Transaction

Retrieves a transaction from BlueSnap.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/retrieve-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlueSnap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/retrieve-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/retrieve-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionId` | string | yes | BlueSnap transaction ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "cardTransactionType": "string",
      "creditCard": {
        "cardLastFourDigits": "string",
        "cardType": "string"
      },
      "currency": "string",
      "processingInfo": {
        "processingStatus": "string"
      },
      "refunds": {
        "balanceAmount": 1,
        "refund": [
          {
            "amount": 1,
            "currency": "string",
            "date": "string",
            "refundTransactionId": 1
          }
        ]
      },
      "transactionApprovalDate": "string",
      "transactionApprovalTime": "string",
      "transactionId": "string",
      "usdAmount": 1,
      "vaultedShopperId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | Transaction amount. |
| `cardTransactionType` | string | Card transaction type. |
| `creditCard.cardLastFourDigits` | string | Card last four digits. |
| `creditCard.cardType` | string | Card type. |
| `currency` | string | Currency. |
| `processingInfo.processingStatus` | string | Processing status. |
| `refunds.balanceAmount` | number | Remaining refundable balance. |
| `refunds.refund[].amount` | number | Refund amount. |
| `refunds.refund[].currency` | string | Refund currency. |
| `refunds.refund[].date` | string | Refund date. |
| `refunds.refund[].refundTransactionId` | number | Refund transaction ID. |
| `transactionApprovalDate` | string | Approval date. |
| `transactionApprovalTime` | string | Approval time. |
| `transactionId` | string | Transaction ID. |
| `usdAmount` | number | USD amount. |
| `vaultedShopperId` | number | Vaulted shopper ID. |

## Native endpoint

Through the native BlueSnap API, this operation is `GET /transactions/:transactionId` (base URL `https://sandbox.bluesnap.com/services/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-transaction.md) for the provider-specific parameters and requirements.

