# Modelry: Create Product Embed



```
POST https://connect.mindcloud.co/v2/universal/apps/modelry/actions/create-product-embed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modelry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modelry/actions/create-product-embed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "product_id": 1,
    "product_viewer.title": "string",
    "product_viewer.kinds[]": [
      "string"
    ],
    "product_viewer.blob_ids[]": [
      "string"
    ],
    "product_viewer.product_asset_ids[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modelry/actions/create-product-embed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "product_id": 1,
      "product_viewer.title": "string",
      "product_viewer.kinds[]": ["string"],
      "product_viewer.blob_ids[]": ["string"],
      "product_viewer.product_asset_ids[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | number | yes | Modelry product ID. |
| `product_viewer.title` | string | yes | Embed title. |
| `product_viewer.kinds[]` | array<string> | yes | Embed kinds array. |
| `product_viewer.blob_ids[]` | array<string> | yes | Signed blob IDs. |
| `product_viewer.product_asset_ids[]` | array<number> | yes | Product asset IDs. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Modelry API returns.

## Native endpoint

Through the native Modelry API, this operation is `POST /v1/products/:product_id/embeds` (base URL `https://api.modelry.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-product-embed.md) for the provider-specific parameters and requirements.

