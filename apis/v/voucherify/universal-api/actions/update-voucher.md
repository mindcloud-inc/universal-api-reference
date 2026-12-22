# Voucherify: Update Voucher

Updates an existing voucher in Voucherify.

```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/update-voucher/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/update-voucher/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/update-voucher/run', {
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
| `metadata` | object | no |  |
| `voucherId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "campaign": "string",
      "campaignId": "string",
      "categories": [
        "string"
      ],
      "category": "string",
      "categoryId": "string",
      "code": "string",
      "createdAt": "string",
      "discount": {},
      "id": "string",
      "metadata": {},
      "object": "string",
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `campaign` | string |  |
| `campaignId` | string |  |
| `categories` | array<string> |  |
| `category` | string |  |
| `categoryId` | string |  |
| `code` | string |  |
| `createdAt` | string |  |
| `discount` | object |  |
| `id` | string |  |
| `metadata` | object |  |
| `object` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Voucherify API, this operation is `PUT /vouchers/:voucherId` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-voucher.md) for the provider-specific parameters and requirements.

