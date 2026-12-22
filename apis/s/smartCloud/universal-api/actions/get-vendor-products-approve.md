# 2Smart Cloud: Approve products



```
POST https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-vendor-products-approve/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Smart Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-vendor-products-approve/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-vendor-products-approve/run', {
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
| `id[]` | array<number> | no | IDs of entities |
| `type` | string | no | Type of product |
| `abbreviation` | number | no | Abbreviation of product |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "id": 1,
      "is_approved": true,
      "is_show_market": true,
      "is_show_schema": true,
      "title": "string",
      "updated": "string",
      "vendor_email": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `id` | number |  |
| `is_approved` | boolean |  |
| `is_show_market` | boolean |  |
| `is_show_schema` | boolean |  |
| `title` | string |  |
| `updated` | string |  |
| `vendor_email` | string |  |

## Native endpoint

Through the native 2Smart Cloud API, this operation is `GET /vendor/products/approve` (base URL `https://cloud.2smart.com/robot/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vendor-products-approve.md) for the provider-specific parameters and requirements.

