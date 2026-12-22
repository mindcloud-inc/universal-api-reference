# Kiwili: Get Product Details

Retrieves details for a product in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-product-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-product-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "product_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-product-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "product_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | number | yes | The Kiwili product ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Active": true,
      "Id": 1,
      "Name": "Ava Chen",
      "Price": 1,
      "SKU": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Active` | boolean |  |
| `Id` | number |  |
| `Name` | string |  |
| `Price` | number |  |
| `SKU` | string |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /product/:product_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-details.md) for the provider-specific parameters and requirements.

