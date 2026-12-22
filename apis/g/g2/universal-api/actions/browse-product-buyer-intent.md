# G2: Browse Product Buyer Intent

Retrieves buyer intent interactions for a product in G2.

```
POST https://connect.mindcloud.co/v2/universal/apps/g2/actions/browse-product-buyer-intent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a G2 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/g2/actions/browse-product-buyer-intent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subjectProductId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/g2/actions/browse-product-buyer-intent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subjectProductId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dimensions` | string | no | Comma-separated list of buyer intent dimensions. |
| `measures` | string | no | Comma-separated list of buyer intent measures. |
| `sort` | string | no | Sort field with optional leading minus for descending order. |
| `subjectProductId` | string | yes | Product UUID for scoped buyer intent. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "categoryId": "string",
        "categorySlug": "string",
        "companyCount": 1,
        "companyDomain": "string",
        "companyId": "string",
        "companyIntentScore": 1,
        "companyName": "Ava Chen",
        "companyState": "string",
        "day": "string",
        "productId": "string",
        "productSlug": "string",
        "signalType": "string",
        "subjectProductId": "string",
        "subjectProductSlug": "string",
        "totalActivity": 1,
        "visitorCount": 1,
        "visitorId": "string"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.categoryId` | string |  |
| `attributes.categorySlug` | string |  |
| `attributes.companyCount` | number |  |
| `attributes.companyDomain` | string |  |
| `attributes.companyId` | string |  |
| `attributes.companyIntentScore` | number |  |
| `attributes.companyName` | string |  |
| `attributes.companyState` | string |  |
| `attributes.day` | string |  |
| `attributes.productId` | string |  |
| `attributes.productSlug` | string |  |
| `attributes.signalType` | string |  |
| `attributes.subjectProductId` | string |  |
| `attributes.subjectProductSlug` | string |  |
| `attributes.totalActivity` | number |  |
| `attributes.visitorCount` | number |  |
| `attributes.visitorId` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native G2 API, this operation is `GET /api/v2/products/:subject_product_id/buyer_intent` (base URL `https://data.g2.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/browse-product-buyer-intent.md) for the provider-specific parameters and requirements.

