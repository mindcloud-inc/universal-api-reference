# Razorpay: Get Payment Card Details

Retrieves card details for a payment from Razorpay.

```
POST https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/get-payment-card-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Razorpay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/get-payment-card-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/get-payment-card-details/run', {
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
| `id` | string | yes | Unique identifier of the payment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emi": true,
      "entity": "string",
      "id": "string",
      "issuer": "string",
      "last4": "string",
      "name": "Ava Chen",
      "network": "string",
      "subType": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emi` | boolean |  |
| `entity` | string |  |
| `id` | string |  |
| `issuer` | string |  |
| `last4` | string |  |
| `name` | string |  |
| `network` | string |  |
| `subType` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Razorpay API, this operation is `GET /v1/payments/:id/card` (base URL `https://api.razorpay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payment-card-details.md) for the provider-specific parameters and requirements.

