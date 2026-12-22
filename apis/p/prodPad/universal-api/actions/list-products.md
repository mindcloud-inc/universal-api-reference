# ProdPad: List Products

Retrieves products from ProdPad.

```
POST https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProdPad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-products/run', {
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
| `group` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "documentation": "string",
      "id": 1,
      "image": {
        "original": "string"
      },
      "kpis": "string",
      "name": "Ava Chen",
      "roadmaps": {
        "id": "string"
      },
      "updated_at": "2026-05-07T12:00:00.000Z",
      "value": "string",
      "vision": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `description` | string |  |
| `documentation` | string |  |
| `id` | number |  |
| `image.original` | string |  |
| `kpis` | string |  |
| `name` | string |  |
| `roadmaps.id` | string |  |
| `updated_at` | date |  |
| `value` | string |  |
| `vision` | string |  |

## Native endpoint

Through the native ProdPad API, this operation is `GET /products` (base URL `https://api.prodpad.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

