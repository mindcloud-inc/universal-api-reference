# Copperx: Get Checkout Session

Retrieves a checkout session from Copperx.

```
POST https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-checkout-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Copperx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-checkout-session/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-checkout-session/run', {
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
| `id` | string | yes | Checkout session ID path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {}
      ],
      "afterCompletion": "string",
      "amountDetails": {},
      "amountNet": "string",
      "amountSubtotal": "string",
      "amountTotal": "string",
      "createdAt": "string",
      "currency": "string",
      "customer": {},
      "customerCreation": "string",
      "customerDetails": {},
      "customerId": "string",
      "customerUpdate": {},
      "customFields": {},
      "discounts": [
        {}
      ],
      "expiresAt": "string",
      "id": "string",
      "isManualPayment": true,
      "lineItems": {},
      "mode": "string",
      "organizationId": "string",
      "paymentIntent": {},
      "paymentMethodTypes": [
        "string"
      ],
      "paymentSetting": {},
      "paymentStatus": "string",
      "status": "string",
      "submitType": "string",
      "successUrl": "https://example.com",
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<object> |  |
| `afterCompletion` | string |  |
| `amountDetails` | object |  |
| `amountNet` | string |  |
| `amountSubtotal` | string |  |
| `amountTotal` | string |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `customer` | object |  |
| `customerCreation` | string |  |
| `customerDetails` | object |  |
| `customerId` | string |  |
| `customerUpdate` | object |  |
| `customFields` | object |  |
| `discounts` | array<object> |  |
| `expiresAt` | string |  |
| `id` | string |  |
| `isManualPayment` | boolean |  |
| `lineItems` | object |  |
| `mode` | string |  |
| `organizationId` | string |  |
| `paymentIntent` | object |  |
| `paymentMethodTypes` | array<string> |  |
| `paymentSetting` | object |  |
| `paymentStatus` | string |  |
| `status` | string |  |
| `submitType` | string |  |
| `successUrl` | string |  |
| `updatedAt` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Copperx API, this operation is `GET /checkout/sessions/{id}` (base URL `https://api.copperx.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-checkout-session.md) for the provider-specific parameters and requirements.

