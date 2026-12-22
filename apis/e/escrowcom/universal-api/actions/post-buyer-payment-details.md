# Escrow.com: Post Buyer Payment Details

Submits buyer payment details in Escrow.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/post-buyer-payment-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Escrow.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/post-buyer-payment-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/post-buyer-payment-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountName` | string | no | Name on the buyer bank account. |
| `bankName` | string | no | Name of the buyer's bank. |
| `bankState` | string | no | State or province for the buyer's bank. |
| `transactionId` | number | yes | The Escrow.com transaction ID. |
| `bankCountry` | string | no | Two-letter country code for the buyer's bank when paying by wire. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Escrow.com API returns.

## Native endpoint

Through the native Escrow.com API, this operation is `POST /transaction/:transaction_id/buyer_payment` (base URL `https://api.escrow-sandbox.com/2017-09-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/post-buyer-payment-details.md) for the provider-specific parameters and requirements.

