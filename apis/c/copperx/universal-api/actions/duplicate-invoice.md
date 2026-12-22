# Copperx: Duplicate Invoice

Duplicates an existing invoice in Copperx.

```
POST https://connect.mindcloud.co/v2/universal/apps/copperx/actions/duplicate-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Copperx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/duplicate-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/copperx/actions/duplicate-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Invoice ID path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowPromotionCodes": true,
      "autoAdvance": true,
      "billingReason": "string",
      "collectionMethod": "string",
      "createdAt": "string",
      "currency": "string",
      "customer": {},
      "customerId": "string",
      "description": "string",
      "id": "string",
      "invoiceNumber": "string",
      "invoiceType": "string",
      "lineItems": {},
      "metadata": {},
      "organizationId": "string",
      "paid": true,
      "paymentSetting": {},
      "paymentSettingId": "string",
      "status": "string",
      "subscriptionId": "string",
      "subTotal": "string",
      "taxRateIds": [
        "string"
      ],
      "total": "string",
      "totalTax": "string",
      "updatedAt": "string",
      "url": "https://example.com",
      "visibility": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowPromotionCodes` | boolean |  |
| `autoAdvance` | boolean |  |
| `billingReason` | string |  |
| `collectionMethod` | string |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `customer` | object |  |
| `customerId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `invoiceNumber` | string |  |
| `invoiceType` | string |  |
| `lineItems` | object |  |
| `metadata` | object |  |
| `organizationId` | string |  |
| `paid` | boolean |  |
| `paymentSetting` | object |  |
| `paymentSettingId` | string |  |
| `status` | string |  |
| `subscriptionId` | string |  |
| `subTotal` | string |  |
| `taxRateIds` | array<string> |  |
| `total` | string |  |
| `totalTax` | string |  |
| `updatedAt` | string |  |
| `url` | string |  |
| `visibility` | number |  |

## Native endpoint

Through the native Copperx API, this operation is `POST /invoices/{id}/duplicate` (base URL `https://api.copperx.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/duplicate-invoice.md) for the provider-specific parameters and requirements.

