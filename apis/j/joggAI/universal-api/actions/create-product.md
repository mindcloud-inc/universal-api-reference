# JoggAI: Create Product



```
POST https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/create-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JoggAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/create-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/create-product/run', {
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
| `description` | string | no | Product description used for video generation context. |
| `name` | string | no | Product name. Required when no product URL is provided. |
| `targetAudience` | string | no | Audience description to improve generated copy. |
| `url` | string | no | Public product URL to analyze. Required when no product name is provided. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "name": "Ava Chen",
      "productId": "string",
      "targetAudience": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `name` | string |  |
| `productId` | string |  |
| `targetAudience` | string |  |
| `url` | string |  |

## Native endpoint

Through the native JoggAI API, this operation is `POST /v2/product` (base URL `https://api.jogg.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-product.md) for the provider-specific parameters and requirements.

