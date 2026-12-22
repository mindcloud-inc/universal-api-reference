# 2Smart Cloud: Clear products abbreviations



```
POST https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-admin-products-clear-abbreviations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Smart Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-admin-products-clear-abbreviations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-admin-products-clear-abbreviations/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "is_approved": true,
      "is_show_market": true,
      "is_show_schema": true,
      "title": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "vendor_email": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `id` | number |  |
| `is_approved` | boolean |  |
| `is_show_market` | boolean |  |
| `is_show_schema` | boolean |  |
| `title` | string |  |
| `updated` | date |  |
| `vendor_email` | string |  |

## Native endpoint

Through the native 2Smart Cloud API, this operation is `GET /admin/products/clear-abbreviations` (base URL `https://cloud.2smart.com/robot/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-admin-products-clear-abbreviations.md) for the provider-specific parameters and requirements.

