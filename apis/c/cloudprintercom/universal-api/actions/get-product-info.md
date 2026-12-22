# Cloudprinter.com: Get Product Info

Retrieves product details from Cloudprinter.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/get-product-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudprinter.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/get-product-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reference": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/get-product-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reference": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reference` | string | yes | Product reference returned by List Products. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availability": "string",
      "files": [
        [
          {}
        ]
      ],
      "name": "Ava Chen",
      "note": "string",
      "options": [
        [
          {}
        ]
      ],
      "reference": "string",
      "specs": [
        [
          {}
        ]
      ],
      "sub_category_type_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availability` | string |  |
| `files[]` | array<object> |  |
| `files[].format` | string |  |
| `files[].template` | string |  |
| `files[].type` | string |  |
| `name` | string |  |
| `note` | string |  |
| `options[]` | array<object> |  |
| `options[].availability` | string |  |
| `options[].default` | number |  |
| `options[].files[]` | array<object> |  |
| `options[].files[].format` | string |  |
| `options[].files[].type` | string |  |
| `options[].note` | string |  |
| `options[].reference` | string |  |
| `options[].type` | string |  |
| `options[].type_name` | string |  |
| `reference` | string |  |
| `specs[]` | array<object> |  |
| `specs[].note` | string |  |
| `specs[].reference` | string |  |
| `specs[].value` | string |  |
| `sub_category_type_id` | number |  |

## Native endpoint

Through the native Cloudprinter.com API, this operation is `POST /cloudcore/1.0/products/info` (base URL `https://api.cloudprinter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-info.md) for the provider-specific parameters and requirements.

