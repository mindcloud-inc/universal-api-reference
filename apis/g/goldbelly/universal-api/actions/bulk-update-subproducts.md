# Goldbelly: Bulk Update Subproducts



```
POST https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/bulk-update-subproducts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goldbelly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/bulk-update-subproducts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subproducts[]": [
      {}
    ],
    "subproducts[].sku": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/bulk-update-subproducts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subproducts[]": [{}],
      "subproducts[].sku": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subproducts[]` | array<object> | yes | Subproducts to update. Each item must include SKU and may include inventory. |
| `subproducts[].sku` | string | yes | Subproduct SKU. |
| `subproducts[].inventory` | number | no | Subproduct inventory quantity. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        {
          "sku": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors[].sku` | string | 422 response error keyed by SKU when subproduct update fails. |

## Native endpoint

Through the native Goldbelly API, this operation is `POST subproducts/bulk_update` (base URL `https://api.goldbelly.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-update-subproducts.md) for the provider-specific parameters and requirements.

