# Envoice: Change Order Shipping Details

Updates order shipping details in Envoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/envoice/actions/change-order-shipping-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Envoice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/envoice/actions/change-order-shipping-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryId": 1,
    "email": "ava@example.com",
    "name": "Ava Chen",
    "orderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/envoice/actions/change-order-shipping-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countryId": 1,
      "email": "ava@example.com",
      "name": "Ava Chen",
      "orderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | no | Shipping street address. |
| `countryId` | number | yes | Shipping country identifier. |
| `email` | string | yes | Shipping recipient email. |
| `name` | string | yes | Shipping recipient name. |
| `orderId` | number | yes | Order identifier whose shipping details should change. |
| `phoneNumber` | string | no | Shipping phone number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Success` | boolean | Whether order shipping details changed. |

## Native endpoint

Through the native Envoice API, this operation is `POST order/changeshippingdetails` (base URL `https://www.envoice.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-order-shipping-details.md) for the provider-specific parameters and requirements.

