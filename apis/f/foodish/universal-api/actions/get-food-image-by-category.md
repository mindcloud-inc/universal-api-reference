# Foodish: Get Food Image by Category



```
POST https://connect.mindcloud.co/v2/universal/apps/foodish/actions/get-food-image-by-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Foodish `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foodish/actions/get-food-image-by-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/foodish/actions/get-food-image-by-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | yes | Foodish food category. The provider documents category availability on its demo site. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "image": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `image` | string | URL of the selected food image. |

## Native endpoint

Through the native Foodish API, this operation is `GET /api/images/:category` (base URL `https://foodish-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-food-image-by-category.md) for the provider-specific parameters and requirements.

