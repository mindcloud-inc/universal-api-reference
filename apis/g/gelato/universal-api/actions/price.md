# Gelato: Price

Retrieves product prices from Gelato by country and currency.

```
POST https://connect.mindcloud.co/v2/universal/apps/gelato/actions/price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gelato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gelato/actions/price/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productUid` | string | yes |  |
| `country` | string | no |  |
| `currency` | string | no |  |
| `pageCount` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "currency": "string",
      "pageCount": 1,
      "price": 1,
      "productUid": "string",
      "quantity": 1,
      "shipmentPrice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string | Country code for the price row. |
| `currency` | string | Currency code for the price row. |
| `pageCount` | number | Page count for the price tier. |
| `price` | number | Product price. |
| `productUid` | string | Gelato product identifier. |
| `quantity` | number | Quantity for the price tier. |
| `shipmentPrice` | number | Shipment price. |

## Native endpoint

Through the native Gelato API, this operation is `GET https://product.gelatoapis.com/v3/products/{{productUid}}/prices` (base URL `https://order.gelatoapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/price.md) for the provider-specific parameters and requirements.

