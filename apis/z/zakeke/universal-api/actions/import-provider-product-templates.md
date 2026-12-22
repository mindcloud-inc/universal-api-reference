# Zakeke: Import Provider Product Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/import-provider-product-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zakeke `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/import-provider-product-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/import-provider-product-templates/run', {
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
| `forceDelete` | boolean | no | Delete previous templates before import. |
| `products[]` | array<object> | no | Provider product list to import as templates. |
| `productTypes[]` | array<object> | no | Provider product types and print constraints. |
| `version` | string | no | Optional payload version. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `canvasBorders[]` | array<object> | no | Optional provider canvas borders. |
| `multiCanvasSettings[]` | array<object> | no | Optional provider multi-canvas settings. |
| `product3DSettings[]` | array<object> | no | Optional provider 3D settings. |
| `resizableSettings[]` | array<object> | no | Optional provider resizable settings. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zakeke API returns.

## Native endpoint

Through the native Zakeke API, this operation is `POST /v2/providerproducts/importTemplates` (base URL `https://api.zakeke.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/import-provider-product-templates.md) for the provider-specific parameters and requirements.

