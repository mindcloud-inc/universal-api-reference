# Reloadify: List Orders

Retrieves orders from Reloadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reloadify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "languageId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/list-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "languageId": "string"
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
| `created_after` | string | no | Only include orders created after this timestamp. |
| `created_before` | string | no | Only include orders created before this timestamp. |
| `languageId` | string | yes | Reloadify language ID. |
| `updated_after` | string | no | Only include orders updated after this timestamp. |
| `updated_before` | string | no | Only include orders updated before this timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkout_id": "string",
      "created_at": "string",
      "currency": "string",
      "custom_attributes": [
        {}
      ],
      "discount_code": "string",
      "id": "string",
      "is_discount_applied": true,
      "number": "string",
      "ordered_at": "string",
      "paid": true,
      "price": 1,
      "product_ids": [
        "string"
      ],
      "profile_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkout_id` | string |  |
| `created_at` | string |  |
| `currency` | string |  |
| `custom_attributes` | array<object> |  |
| `discount_code` | string |  |
| `id` | string |  |
| `is_discount_applied` | boolean |  |
| `number` | string |  |
| `ordered_at` | string |  |
| `paid` | boolean |  |
| `price` | number |  |
| `product_ids` | array<string> |  |
| `profile_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Reloadify API, this operation is `GET /v2/languages/:language_id/orders` (base URL `https://api.reloadify.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

