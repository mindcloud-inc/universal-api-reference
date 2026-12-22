# Copperx: Deactivate Payment Link

Deactivates a payment link in Copperx.

```
POST https://connect.mindcloud.co/v2/universal/apps/copperx/actions/deactivate-payment-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Copperx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/deactivate-payment-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkId": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/copperx/actions/deactivate-payment-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkId": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkId` | string | yes | Payment link ID path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "afterCompletion": "string",
      "allowedChains": [
        {}
      ],
      "allowPromotionCodes": true,
      "amount": "string",
      "billingAddressCollection": true,
      "createdAt": "string",
      "currencies": [
        "string"
      ],
      "currency": "string",
      "customFields": {},
      "description": "string",
      "emailCollection": true,
      "id": "string",
      "image": "string",
      "isActive": true,
      "nameCollection": true,
      "organizationId": "string",
      "phoneNumberCollection": true,
      "preferredCurrency": "string",
      "priceType": "string",
      "productId": "string",
      "shippingAddressCollection": true,
      "submitType": "string",
      "tags": [
        "string"
      ],
      "title": "string",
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
| `afterCompletion` | string |  |
| `allowedChains` | array<object> |  |
| `allowPromotionCodes` | boolean |  |
| `amount` | string |  |
| `billingAddressCollection` | boolean |  |
| `createdAt` | string |  |
| `currencies` | array<string> |  |
| `currency` | string |  |
| `customFields` | object |  |
| `description` | string |  |
| `emailCollection` | boolean |  |
| `id` | string |  |
| `image` | string |  |
| `isActive` | boolean |  |
| `nameCollection` | boolean |  |
| `organizationId` | string |  |
| `phoneNumberCollection` | boolean |  |
| `preferredCurrency` | string |  |
| `priceType` | string |  |
| `productId` | string |  |
| `shippingAddressCollection` | boolean |  |
| `submitType` | string |  |
| `tags` | array<string> |  |
| `title` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Copperx API, this operation is `POST /payment-links/{linkId}/deactivate` (base URL `https://api.copperx.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/deactivate-payment-link.md) for the provider-specific parameters and requirements.

