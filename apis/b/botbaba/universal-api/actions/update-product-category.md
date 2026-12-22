# Botbaba: Update Product Category



```
POST https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/update-product-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botbaba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/update-product-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "botId": 1,
    "categoryName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/update-product-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "botId": 1,
      "categoryName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Category identifier. |
| `botId` | number | yes | Bot identifier. |
| `categoryName` | string | yes | Category name. |
| `description` | string | no | Category description. |
| `isActive` | boolean | no | Whether the category is active. |
| `isPopular` | boolean | no | Whether the category is popular. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `status` | boolean |  |

## Native endpoint

Through the native Botbaba API, this operation is `POST /api/EditProductCategory` (base URL `https://app.botbaba.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product-category.md) for the provider-specific parameters and requirements.

