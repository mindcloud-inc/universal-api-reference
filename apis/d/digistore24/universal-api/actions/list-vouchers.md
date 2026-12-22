# Digistore24: List Vouchers

Retrieves a list of voucher codes from Digistore24.

```
POST https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/list-vouchers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digistore24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/list-vouchers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digistore24/actions/list-vouchers/run', {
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
      "code": "string",
      "countLeft": 1,
      "currency": "string",
      "expiresAt": "string",
      "firstAmount": 1,
      "firstRate": 1,
      "id": 1,
      "isCountLimited": "string",
      "isDiscardingEarlyBird": "string",
      "otherAmounts": 1,
      "otherRates": 1,
      "productIds": "string",
      "upgradePolicy": "string",
      "validUntil": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Voucher code |
| `countLeft` | number | Remaining usage count |
| `currency` | string | Currency code |
| `expiresAt` | string | Expiration date |
| `firstAmount` | number | Discount amount for first payment |
| `firstRate` | number | Discount rate for first payment |
| `id` | number | Voucher ID |
| `isCountLimited` | string | Whether voucher usage is limited |
| `isDiscardingEarlyBird` | string | Whether early bird discount is discarded |
| `otherAmounts` | number | Discount amount for subsequent payments |
| `otherRates` | number | Discount rate for subsequent payments |
| `productIds` | string | Applicable product IDs or all |
| `upgradePolicy` | string | Upgrade policy |
| `validUntil` | string | Validity end date |

## Native endpoint

Through the native Digistore24 API, this operation is `POST /listVouchers` (base URL `https://www.digistore24.com/api/call`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vouchers.md) for the provider-specific parameters and requirements.

