# Rithum for Brands: List Product Quantities

Retrieve Quantities for a specified Product at all Distribution Centers.

```
POST https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-product-quantities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rithum for Brands `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-product-quantities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "prodID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/list-product-quantities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "prodID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | The Rithum-defined unique ID (not the Sku value) of the product. *Bugged* |
| `prodID` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableQuantity": 1,
      "distributionCenterID": 1,
      "productID": 1,
      "profileID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableQuantity` | number |  |
| `distributionCenterID` | number |  |
| `productID` | number |  |
| `profileID` | number |  |

## Native endpoint

Through the native Rithum for Brands API, this operation is `GET Products(:prodID)/DCQuantities` (base URL `https://api.channeladvisor.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-product-quantities.md) for the provider-specific parameters and requirements.

