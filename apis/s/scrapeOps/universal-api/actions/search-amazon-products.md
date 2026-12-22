# ScrapeOps: Search Amazon Products

Retrieves Amazon search results from ScrapeOps.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/search-amazon-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapeOps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/search-amazon-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/search-amazon-products/run', {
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
| `query` | string | no | Amazon search query. |
| `url` | string | no | Full Amazon search URL to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asin": "string",
      "badge": "string",
      "image": "string",
      "name": "Ava Chen",
      "original_price": 1,
      "price": 1,
      "shipping": "string",
      "stars": 1,
      "total_reviews": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asin` | string | Amazon ASIN. |
| `badge` | string | Product badge. |
| `image` | string | Product image URL. |
| `name` | string | Product name. |
| `original_price` | number | Original price. |
| `price` | number | Current price. |
| `shipping` | string | Shipping text. |
| `stars` | number | Average star rating. |
| `total_reviews` | number | Total reviews. |
| `url` | string | Product URL. |

## Native endpoint

Through the native ScrapeOps API, this operation is `GET https://proxy.scrapeops.io/v1/structured-data/amazon/search` (base URL `http://headers.scrapeops.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-amazon-products.md) for the provider-specific parameters and requirements.

