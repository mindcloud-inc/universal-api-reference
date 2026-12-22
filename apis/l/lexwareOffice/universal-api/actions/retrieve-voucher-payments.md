# Lexware Office: Retrieve Voucher Payments

Retrieves payment information for a voucher in Lexware Office.

```
POST https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/retrieve-voucher-payments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lexware Office `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/retrieve-voucher-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voucherId": "780a9985-29a1-4daa-aa9c-196ee0dd99f5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/retrieve-voucher-payments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voucherId": "780a9985-29a1-4daa-aa9c-196ee0dd99f5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voucherId` | string | yes | Voucher ID from Lexware. Example: `780a9985-29a1-4daa-aa9c-196ee0dd99f5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "openAmount": 1,
      "paymentItems": [
        {}
      ],
      "paymentStatus": "string",
      "voucherStatus": "string",
      "voucherType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string | Currency of the voucher payment state. |
| `openAmount` | number | Remaining open amount on the voucher. |
| `paymentItems` | array<object> | Payment items associated with the voucher. |
| `paymentStatus` | string | Payment status classification for the voucher. |
| `voucherStatus` | string | Current voucher status. |
| `voucherType` | string | Voucher type for the payment state. |

## Native endpoint

Through the native Lexware Office API, this operation is `GET /v1/payments/:voucherId` (base URL `https://api.lexware.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-voucher-payments.md) for the provider-specific parameters and requirements.

