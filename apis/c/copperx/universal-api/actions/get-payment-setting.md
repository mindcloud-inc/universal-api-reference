# Copperx: Get Payment Setting

Retrieves organization payment settings from Copperx.

```
POST https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-payment-setting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Copperx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-payment-setting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-payment-setting/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "allowedChains": [
        {}
      ],
      "allowedCurrencies": [
        "string"
      ],
      "allowSplitPayments": true,
      "allowSwap": true,
      "applyFee": true,
      "applyGasFee": true,
      "applyWalletScreening": true,
      "createdAt": "string",
      "feePercentage": 1,
      "id": "string",
      "paymentMethodTypes": [
        "string"
      ],
      "preferredChainId": 1,
      "preferredCurrency": "string",
      "slippagePercentage": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowedChains` | array<object> |  |
| `allowedCurrencies` | array<string> |  |
| `allowSplitPayments` | boolean |  |
| `allowSwap` | boolean |  |
| `applyFee` | boolean |  |
| `applyGasFee` | boolean |  |
| `applyWalletScreening` | boolean |  |
| `createdAt` | string |  |
| `feePercentage` | number |  |
| `id` | string |  |
| `paymentMethodTypes` | array<string> |  |
| `preferredChainId` | number |  |
| `preferredCurrency` | string |  |
| `slippagePercentage` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Copperx API, this operation is `GET /organization/payment-setting` (base URL `https://api.copperx.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payment-setting.md) for the provider-specific parameters and requirements.

