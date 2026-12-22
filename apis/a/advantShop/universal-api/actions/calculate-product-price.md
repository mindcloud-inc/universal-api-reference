# AdvantShop: Calculate Product Price

Calculates a product price in AdvantShop.

```
POST https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/calculate-product-price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AdvantShop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/calculate-product-price/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/calculate-product-price/run', {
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
| `id` | string | yes | Product identifier from AdvantShop. |
| `offerId` | number | no | Product offer identifier for price calculation. |
| `amount` | number | no | Product quantity for price calculation. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "discount": 1,
      "price": 1,
      "priceFormatted": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `discount` | number |  |
| `price` | number |  |
| `priceFormatted` | string |  |

## Native endpoint

Through the native AdvantShop API, this operation is `POST /products/{id}/price` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-product-price.md) for the provider-specific parameters and requirements.

