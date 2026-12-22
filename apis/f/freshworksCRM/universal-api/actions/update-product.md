# Freshworks CRM: Update Product

Updates an existing product in Freshworks CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/update-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshworks CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/update-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "product": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/update-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "product": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `product` | object | yes |  |
| `product.baseCurrencyValue` | number | no |  |
| `product.currencyValue` | number | no |  |
| `product.description` | string | no |  |
| `product.displayName` | string | no |  |
| `product.name` | string | no |  |
| `product.unitPrice` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "product": {
        "created_at": "2026-05-07T12:00:00.000Z",
        "creater_id": 1,
        "description": "string",
        "id": 1,
        "is_active": true,
        "is_deleted": true,
        "name": "Ava Chen",
        "pricing_type": 1,
        "updated_at": "2026-05-07T12:00:00.000Z",
        "updater_id": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `product.created_at` | date |  |
| `product.creater_id` | number |  |
| `product.description` | string |  |
| `product.id` | number |  |
| `product.is_active` | boolean |  |
| `product.is_deleted` | boolean |  |
| `product.name` | string |  |
| `product.pricing_type` | number |  |
| `product.updated_at` | date |  |
| `product.updater_id` | number |  |

## Native endpoint

Through the native Freshworks CRM API, this operation is `PUT /api/cpq/products/:id` (base URL `https://{{credentials.bundleAlias}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product.md) for the provider-specific parameters and requirements.

