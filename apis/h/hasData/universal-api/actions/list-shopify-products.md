# HasData: List Shopify Products

Retrieves Shopify products from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-shopify-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-shopify-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/list-shopify-products/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collection` | string | no | Collection handle to filter products. |
| `limit` | number | no | Maximum number of products to retrieve. |
| `page` | number | no | Page number of product results. |
| `url` | string | yes | Shopify store URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "products": [
        {}
      ],
      "requestMetadata": {
        "id": "string",
        "json": "string",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `products` | array<object> | Shopify products returned for the store query. |
| `requestMetadata.id` | string | HasData request identifier. |
| `requestMetadata.json` | string | URL to the JSON payload file. |
| `requestMetadata.status` | string | Request status returned by HasData. |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/shopify/products` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shopify-products.md) for the provider-specific parameters and requirements.

