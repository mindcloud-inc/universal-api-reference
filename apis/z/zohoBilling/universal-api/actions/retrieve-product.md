# Zoho Billing: Retrieve Product



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoBilling/actions/retrieve-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Billing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBilling/actions/retrieve-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoBilling/actions/retrieve-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Unique identifier of the product. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "message": "string",
      "product": {
        "autonumber_enabled": true,
        "created_at": "2026-05-07T12:00:00.000Z",
        "created_time": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "items_associated": [
          [
            {}
          ]
        ],
        "name": "Ava Chen",
        "next_number": "string",
        "prefix_string": "string",
        "product_digest": "string",
        "product_id": "string",
        "status": "string",
        "updated_time": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `message` | string |  |
| `product` | object |  |
| `product.autonumber_enabled` | boolean |  |
| `product.created_at` | date |  |
| `product.created_time` | date |  |
| `product.description` | string |  |
| `product.items_associated[]` | array<object> |  |
| `product.name` | string |  |
| `product.next_number` | string |  |
| `product.prefix_string` | string |  |
| `product.product_digest` | string |  |
| `product.product_id` | string |  |
| `product.status` | string |  |
| `product.updated_time` | date |  |

## Native endpoint

Through the native Zoho Billing API, this operation is `GET /products/:product_id` (base URL `{{credentials.accessTokenRequest.api_domain}}/billing/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-product.md) for the provider-specific parameters and requirements.

