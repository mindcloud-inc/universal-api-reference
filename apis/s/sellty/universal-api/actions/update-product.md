# Sellty: Update Product



```
POST https://connect.mindcloud.co/v2/universal/apps/sellty/actions/update-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sellty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sellty/actions/update-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vendorCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sellty/actions/update-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vendorCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vendorCode` | string | yes | Product SKU/vendor code to update. |
| `categoryId` | string | no | Product category ID. |
| `price` | string | no | Product price. |
| `amount` | number | no | Available product quantity. |
| `amountWait` | number | no | Expected product quantity. |
| `status` | boolean | no | Product active status. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `volume` | string | no | Product volume. |
| `weight` | string | no | Product weight. |
| `length` | string | no | Product length. |
| `width` | string | no | Product width. |
| `height` | string | no | Product height. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | boolean | Whether the product was updated. |

## Native endpoint

Through the native Sellty API, this operation is `POST /seller/api/v-1-0/set-product` (base URL `https://my.sellty.ru`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product.md) for the provider-specific parameters and requirements.

