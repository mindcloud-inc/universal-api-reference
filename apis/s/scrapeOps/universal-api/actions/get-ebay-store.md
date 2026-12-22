# ScrapeOps: Get Ebay Store

Retrieves eBay store data from ScrapeOps.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/get-ebay-store/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapeOps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/get-ebay-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/get-ebay-store/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storeName` | string | no | eBay store name to fetch. |
| `url` | string | no | Full eBay store URL to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "banner": {
        "image": "string"
      },
      "products": {
        "more": "string",
        "products": [
          {
            "name": [
              "Ava Chen"
            ],
            "price": [
              "string"
            ]
          }
        ]
      },
      "seller": {
        "logo": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `banner.image` | string | Banner image URL. |
| `products.more` | string | More products URL. |
| `products.products[].name` | array<string> | Store product names. |
| `products.products[].price` | array<string> | Store product prices. |
| `seller.logo` | string | Seller logo URL. |
| `seller.name` | string | Seller name. |

## Native endpoint

Through the native ScrapeOps API, this operation is `GET https://proxy.scrapeops.io/v1/structured-data/ebay/store` (base URL `http://headers.scrapeops.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ebay-store.md) for the provider-specific parameters and requirements.

