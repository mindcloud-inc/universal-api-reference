# Revi.io Reviews: Get Product Review Info

Retrieves product review info from Revi.io Reviews.

```
POST https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/get-product-review-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revi.io Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/get-product-review-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idProduct": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/get-product-review-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idProduct": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idProduct` | string | yes | The product ID to inspect. |
| `idStore` | string | no | Marketplace store ID when querying marketplace data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Envelope containing the returned product rating object. |
| `success` | boolean | Whether the product review info request succeeded. |

## Native endpoint

Through the native Revi.io Reviews API, this operation is `GET /product_info` (base URL `https://api.revi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-review-info.md) for the provider-specific parameters and requirements.

