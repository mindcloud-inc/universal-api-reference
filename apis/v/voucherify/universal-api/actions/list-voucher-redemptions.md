# Voucherify: List Voucher Redemptions

Retrieves a voucher's redemptions from Voucherify.

```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/list-voucher-redemptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/list-voucher-redemptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voucherId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/list-voucher-redemptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voucherId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voucherId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataRef": "string",
      "object": "string",
      "quantity": 1,
      "redeemedQuantity": 1,
      "redemptionEntries": [
        {}
      ],
      "total": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataRef` | string |  |
| `object` | string |  |
| `quantity` | number |  |
| `redeemedQuantity` | number |  |
| `redemptionEntries` | array<object> |  |
| `total` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Voucherify API, this operation is `GET /vouchers/:voucherId/redemptions` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voucher-redemptions.md) for the provider-specific parameters and requirements.

