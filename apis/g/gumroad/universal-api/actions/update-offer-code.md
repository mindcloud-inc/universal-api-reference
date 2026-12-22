# Gumroad: Update Offer Code

Updates an existing offer code in Gumroad.

```
POST https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/update-offer-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gumroad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/update-offer-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/update-offer-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string",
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
| `productId` | string | yes | The product ID. |
| `id` | string | yes | The offer code ID. |
| `offerCode` | string | no | The offer code name. |
| `maxPurchaseCount` | number | no | The maximum number of redemptions allowed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "offerCode": {
        "amountCents": 1,
        "id": "string",
        "maxPurchaseCount": 1,
        "name": "Ava Chen",
        "universal": true
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `offerCode` | object |  |
| `offerCode.amountCents` | number |  |
| `offerCode.id` | string |  |
| `offerCode.maxPurchaseCount` | number |  |
| `offerCode.name` | string |  |
| `offerCode.universal` | boolean |  |
| `success` | boolean |  |

## Native endpoint

Through the native Gumroad API, this operation is `PUT /products/:product_id/offer_codes/:id` (base URL `https://api.gumroad.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-offer-code.md) for the provider-specific parameters and requirements.

